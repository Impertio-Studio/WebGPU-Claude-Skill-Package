# Research Fragment: WebGPU Host-Side API Surface

> Scope: host-side WebGPU JavaScript/TypeScript API (NOT WGSL shader language).
> Phase 2 deep research. Verification date: 2026-05-20.
> Baseline: WebGPU 1.0-stable spec. Chrome 113+, Safari 26+ (formerly tracked as "Safari 18+"
> in the masterplan; WebKit shipped WebGPU in the Safari 26 / iOS 26 family in mid-2025),
> Firefox 141+ (Windows-only at first ship, July 2025).

All API names, descriptor field names, enum values, and method signatures below were
verified via WebFetch against the W3C WebGPU specification, the gpuweb editor's
explainer, MDN, and Chrome release blogs. See "Verified Sources" at the end.

---

## 1. Architecture / Runtime Model

WebGPU is a layered API. The entry point is `navigator.gpu` (also `WorkerNavigator.gpu`
inside Web Workers), which exposes the `GPU` interface. WebGPU requires a **secure
context** (HTTPS or `localhost`); on insecure origins `navigator.gpu` is `undefined`.

Initialization is a three-step asynchronous chain:

```js
const adapter = await navigator.gpu.requestAdapter(options?);   // Promise<GPUAdapter | null>
const device  = await adapter.requestDevice(descriptor?);        // Promise<GPUDevice>
const queue   = device.queue;                                    // GPUQueue (property, not a call)
```

`GPU.requestAdapter(options)` accepts a `GPURequestAdapterOptions` descriptor with
exactly two fields: `powerPreference` (`"low-power"` | `"high-performance"`, optional —
omitting it lets the UA choose) and `forceFallbackAdapter` (boolean, optional). It
returns `Promise<GPUAdapter | null>`; **null is a valid resolution**, not a rejection,
so code MUST null-check the adapter. `GPUAdapter` exposes `features`
(`GPUSupportedFeatures`, a set-like object), `limits` (`GPUSupportedLimits`), and the
`info` property (`GPUAdapterInfo` with `vendor`, `architecture`, `device`, `description`).

`GPUAdapter.requestDevice(descriptor)` takes a `GPUDeviceDescriptor` with fields
`label`, `requiredFeatures` (`GPUFeatureName[]`, default `[]`), `requiredLimits`
(`Record<string, number>`), and `defaultQueue` (`GPUQueueDescriptor`).

**Why adapter and device are separate** (verified against the gpuweb explainer): the
adapter represents a *physical* WebGPU implementation (a discrete GPU, integrated GPU,
or software fallback). The device is a *logical* connection that "abstracts away the
underlying implementation" so that the owner "can act as if it is the only user of the
adapter." The device is the root owner of every object created from it; when the device
is lost, all child objects are freed together. This separation enables multiplexing
(many web apps share one physical GPU safely), security isolation, and clean device
re-creation after loss. `GPUDevice` exposes `features`, `limits`, `queue`, the `lost`
promise (`Promise<GPUDeviceLostInfo>`), `createBuffer`, `createTexture`,
`createShaderModule`, `createBindGroupLayout`, `createPipelineLayout`,
`createRenderPipeline(Async)`, `createComputePipeline(Async)`, `createCommandEncoder`,
`createSampler`, `pushErrorScope`, `popErrorScope`, and `destroy()`.

The runtime model has four phases: **initialization** (once), **recording** (build
commands per frame via a `GPUCommandEncoder`), **submission** (`queue.submit`), and
**asynchronous validation/execution** on the GPU timeline.

**Anti-pattern**: requesting an adapter once and assuming `device` is non-null.
`requestAdapter()` can return `null` (no compatible GPU), and `requestDevice()` "never
throws for runtime failures" — per the explainer it resolves to a `GPUDevice` that has
*already been lost*. Code that does not check both `adapter !== null` and
`device.lost` silently produces a dead device. Calling `device.queue` as a method
(`device.queue()`) is also wrong — it is a read-only property.

## 2. Limits and Features

`GPUAdapter.limits` and `GPUDevice.limits` are `GPUSupportedLimits` objects. Every limit
has a spec-mandated **default**; an adapter may report higher (for `maximum`-class
limits) or lower (for `minimum`/`alignment`-class limits) values. Verified default
values include: `maxTextureDimension1D` 8192, `maxTextureDimension2D` 8192,
`maxTextureDimension3D` 2048, `maxTextureArrayLayers` 256, `maxBindGroups` 4,
`maxBindGroupsPlusVertexBuffers` 24, `maxBindingsPerBindGroup` 1000,
`maxUniformBuffersPerShaderStage` 12, `maxStorageBuffersPerShaderStage` 8 (raised to
10 in Chrome 120-era updates),`maxSampledTexturesPerShaderStage` 16,
`maxUniformBufferBindingSize` 65536, `maxStorageBufferBindingSize` 134217728 (128 MiB),
`minUniformBufferOffsetAlignment` 256, `minStorageBufferOffsetAlignment` 256,
`maxBufferSize`, `maxVertexBuffers`, `maxVertexAttributes`, `maxColorAttachments`,
`maxColorAttachmentBytesPerSample` (up to 64 requestable), `maxComputeWorkgroupStorageSize`,
`maxComputeInvocationsPerWorkgroup`, `maxComputeWorkgroupSizeX/Y/Z`, and
`maxComputeWorkgroupsPerDimension`.

Feature negotiation: pass `requiredLimits` and `requiredFeatures` to `requestDevice()`.
The spec's negotiation algorithm starts from the adapter's default limits; for each
`(key, value)` in `requiredLimits` it updates the limit only if `value` is "better"
than the current value. **A device validates API calls against the negotiated limits,
not the adapter's full limits** — requesting a lower limit deliberately is a valid way
to test portability. Requesting a limit *better* than the adapter supports, or a
`GPUFeatureName` the adapter does not list, causes `requestDevice()` to **fail** (no
silent clamping).

Verified `GPUFeatureName` enum values: `"depth-clip-control"`, `"depth32float-stencil8"`,
`"texture-compression-bc"`, `"texture-compression-etc2"`, `"texture-compression-astc"`,
`"timestamp-query"`, `"indirect-first-instance"`, `"shader-f16"`,
`"rg11b10ufloat-renderable"`, `"bgra8unorm-storage"`, `"float32-filterable"`,
`"float32-blendable"`, `"clip-distances"`, `"dual-source-blending"`, `"subgroups"`.
`shader-f16` shipped in Chrome 120; `dual-source-blending` in Chrome 130; `subgroups`
shipped after a long origin-trial period. **Anti-pattern**: assuming a feature is
present because one browser supports it — always test `adapter.features.has("...")`
before adding it to `requiredFeatures`, otherwise device creation fails on machines
lacking that feature. The correct pattern is `requiredFeatures: adapter.features.has("shader-f16") ? ["shader-f16"] : []`.

## 3. Pipeline Architecture

A `GPUShaderModule` is created with `device.createShaderModule({ code, sourceMap?,
compilationHints? })`, where `code` is the WGSL source string. `module.getCompilationInfo()`
returns `Promise<GPUCompilationInfo>` containing `GPUCompilationMessage[]` (each with
`message`, `type` of `"error"`/`"warning"`/`"info"`, `lineNum`, `linePos`).

`GPURenderPipelineDescriptor` fields: `label`, `layout`, `vertex`, `primitive`,
`depthStencil`, `multisample`, `fragment`. `vertex` is `{ module, entryPoint?,
constants?, buffers? }`; each buffer is `{ arrayStride, stepMode ("vertex"|"instance"),
attributes: [{ shaderLocation, offset, format }] }`. `fragment` is `{ module,
entryPoint?, constants?, targets: [{ format, blend?, writeMask? }] }`. `primitive` is
`{ topology, stripIndexFormat?, frontFace ("ccw"|"cw"), cullMode ("none"|"front"|"back") }`.
`multisample` is `{ count, mask, alphaToCoverageEnabled }`.

`GPUComputePipelineDescriptor` fields: `label`, `layout`, `compute` (`{ module,
entryPoint?, constants? }`).

The `layout` field is either a `GPUPipelineLayout` (from
`device.createPipelineLayout({ bindGroupLayouts: [...] })`) or the string `"auto"`.
With `"auto"`, the pipeline generates implicit bind-group layouts retrievable via
`pipeline.getBindGroupLayout(index)`. **Auto-layout bind groups are NOT reusable across
pipelines** — a bind group made from `pipelineA.getBindGroupLayout(0)` cannot be bound
to `pipelineB`. For shared resources across multiple pipelines, an explicit
`GPUPipelineLayout` is mandatory.

`createRenderPipelineAsync()` / `createComputePipelineAsync()` return
`Promise<GPU*Pipeline>` and compile off the main thread. **Anti-pattern**: calling
synchronous `createRenderPipeline()` for many heavy shaders during a frame causes
visible jank; prefer the async variants during loading. Another mistake: the pipeline's
fragment target `format` must equal the render-pass attachment's texture format, or
pipeline creation/render fails validation.

## 4. Buffers

`device.createBuffer({ label?, size, usage, mappedAtCreation? })` returns a `GPUBuffer`.
`size` is in bytes; **when `mappedAtCreation: true`, `size` MUST be a multiple of 4**.
`usage` is a bitmask of `GPUBufferUsage` flags: `MAP_READ`, `MAP_WRITE`, `COPY_SRC`,
`COPY_DST`, `INDEX`, `VERTEX`, `UNIFORM`, `STORAGE`, `INDIRECT`, `QUERY_RESOLVE`,
combined with `|`. Critical restriction: **`MAP_READ` may only be combined with
`COPY_DST`; `MAP_WRITE` may only be combined with `COPY_SRC`** — mixing `MAP_*` with
`STORAGE`/`UNIFORM`/`VERTEX` etc. fails validation.

`GPUBuffer` methods: `mapAsync(mode, offset?, size?)` → `Promise<undefined>`;
`getMappedRange(offset?, size?)` → `ArrayBuffer`; `unmap()`; `destroy()`. `mode` is
`GPUMapMode.READ` or `GPUMapMode.WRITE`. Verified alignment rules: `mapAsync` `offset`
must be a multiple of **8**, `size` a multiple of **4**; `getMappedRange` `offset` must
be a multiple of **8**, `size` a multiple of **4**. The buffer mapping state machine is
`unmapped → pending → mapped`; `unmap()` returns it to `unmapped` and **invalidates any
`ArrayBuffer` returned by `getMappedRange`** (further reads/writes throw).

`mappedAtCreation: true` gives a buffer that is immediately mapped for writing without
`COPY_DST` usage — the idiomatic way to upload initial vertex/index data. `queue.writeBuffer(buffer, bufferOffset, data, dataOffset?, size?)` is the simplest CPU→GPU
path; `bufferOffset` and `size` must both be multiples of 4.

The **staging buffer pattern** for GPU→CPU readback (verified against the explainer):
create a buffer with `COPY_DST | MAP_READ`, `copyBufferToBuffer` the result into it,
`queue.submit`, then `await stagingBuffer.mapAsync(GPUMapMode.READ)`,
`getMappedRange()`, copy out, `unmap()`. **Anti-pattern**: attempting a synchronous read
of GPU output, or reading a `STORAGE` buffer directly — storage buffers cannot be
mapped; you must copy into a separate `MAP_READ` staging buffer first. Async mapping is
mandatory because the GPU may still be executing operations on the buffer.

## 5. Textures

`device.createTexture({ label?, size, mipLevelCount?, sampleCount?, dimension?,
format, usage, viewFormats? })` returns a `GPUTexture`. `size` is `[w, h, depthOrArrayLayers]`
or `{ width, height, depthOrArrayLayers }` (height/depth default 1). `dimension` is
`"1d"`/`"2d"`/`"3d"` (default `"2d"`). `sampleCount` is 1 or 4 (4 = MSAA). `usage` is a
`GPUTextureUsage` bitmask: `COPY_SRC`, `COPY_DST`, `TEXTURE_BINDING`, `STORAGE_BINDING`,
`RENDER_ATTACHMENT`.

Key `GPUTextureFormat` values: 8-bit `"rgba8unorm"`, `"rgba8unorm-srgb"`, `"bgra8unorm"`,
`"bgra8unorm-srgb"`; float `"r16float"`/`"rgba16float"`, `"r32float"`/`"rgba32float"`;
depth/stencil `"depth16unorm"`, `"depth24plus"`, `"depth24plus-stencil8"`,
`"depth32float"`, `"depth32float-stencil8"` (the last gated behind the
`depth32float-stencil8` feature). The **preferred canvas format** comes from
`navigator.gpu.getPreferredCanvasFormat()` — returns `"bgra8unorm"` or `"rgba8unorm"`
depending on platform; hardcoding `"bgra8unorm"` is an anti-pattern that costs a
conversion on some devices.

`texture.createView({ format?, dimension?, aspect?, baseMipLevel?, mipLevelCount?,
baseArrayLayer?, arrayLayerCount? })` returns a `GPUTextureView`. `GPUTextureViewDimension`
values: `"1d"`, `"2d"`, `"2d-array"`, `"cube"`, `"cube-array"`, `"3d"`. `aspect` is
`"all"` / `"depth-only"` / `"stencil-only"`.

Samplers: `device.createSampler({ addressModeU/V/W, magFilter, minFilter, mipmapFilter,
lodMinClamp, lodMaxClamp, compare?, maxAnisotropy })`. A sampler with a `compare`
function is a *comparison* sampler (for shadow maps) and must match a `"comparison"`
sampler binding. **Anti-pattern**: using a `"non-filtering"` sampler binding type with a
filtering sampler, or sampling a `float32` texture with a filtering sampler without the
`float32-filterable` feature — both fail validation.

## 6. Bind Groups

`device.createBindGroupLayout({ label?, entries: [...] })` defines the shape;
`device.createBindGroup({ label?, layout, entries: [...] })` binds concrete resources.
Each `GPUBindGroupLayoutEntry` has `binding` (matches WGSL `@binding(n)`), `visibility`
(a `GPUShaderStage` bitmask: `VERTEX`, `FRAGMENT`, `COMPUTE`), and exactly one resource
layout object:

- `buffer`: `{ type ("uniform"|"storage"|"read-only-storage"), hasDynamicOffset, minBindingSize }`
- `sampler`: `{ type ("filtering"|"non-filtering"|"comparison") }`
- `texture`: `{ sampleType ("float"|"unfilterable-float"|"depth"|"sint"|"uint"), viewDimension, multisampled }`
- `storageTexture`: `{ access ("write-only"|"read-only"|"read-write"), format, viewDimension }`
- `externalTexture`: `{}` (empty object)

A `GPUBindGroup` entry is `{ binding, resource }` where `resource` is a `GPUSampler`,
`GPUTextureView`, `GPUExternalTexture`, or a `GPUBufferBinding`
(`{ buffer, offset?, size? }`).

**Dynamic offsets**: when a buffer layout entry sets `hasDynamicOffset: true`, the
offset is supplied at draw time via `passEncoder.setBindGroup(index, bindGroup,
dynamicOffsets)`. Each dynamic offset MUST be a multiple of `minUniformBufferOffsetAlignment`
(256) for uniform buffers or `minStorageBufferOffsetAlignment` (256) for storage buffers.

**Anti-pattern**: passing a dynamic offset that is not 256-aligned (a very common bug —
developers compute offsets as `i * structSize` where `structSize` is e.g. 192 bytes).
The struct must be padded to a 256-byte stride. Another anti-pattern: mixing auto-layout
and explicit bind groups — a bind group from `pipeline.getBindGroupLayout(0)` is bound
to that pipeline only. `storageTexture` `viewDimension` cannot be `"cube"`/`"cube-array"`.

## 7. Command Submission

`device.createCommandEncoder({ label? })` → `GPUCommandEncoder`. Render work uses
`encoder.beginRenderPass(descriptor)`; compute work uses `encoder.beginComputePass({
label?, timestampWrites? })`.

`GPURenderPassDescriptor`: `colorAttachments` (array of `{ view, depthSlice?,
resolveTarget?, clearValue?, loadOp, storeOp }`), `depthStencilAttachment`
(`{ view, depthClearValue?, depthLoadOp?, depthStoreOp?, depthReadOnly?,
stencilClearValue?, stencilLoadOp?, stencilStoreOp?, stencilReadOnly? }`),
`occlusionQuerySet?`, `timestampWrites?`, `maxDrawCount?` (default 50000000).
`loadOp` is `"clear"` | `"load"`; `storeOp` is `"store"` | `"discard"`. `view` and
`resolveTarget` must be `GPUTextureView` objects.

Copy methods on the encoder:
`copyBufferToBuffer(source, sourceOffset, destination, destinationOffset, size)`;
`copyBufferToTexture(source, destination, copySize)`;
`copyTextureToBuffer(source, destination, copySize)`;
`copyTextureToTexture(source, destination, copySize)`. For buffer-texture copies the
buffer side is a `GPUTexelCopyBufferInfo` (`{ buffer, offset?, bytesPerRow?,
rowsPerImage? }`) and the texture side a `GPUTexelCopyTextureInfo` (`{ texture, mipLevel?,
origin?, aspect? }`). **`bytesPerRow` MUST be a multiple of 256.**

`encoder.finish()` returns a `GPUCommandBuffer`; `queue.submit([commandBuffer, ...])`
schedules it. `queue.onSubmittedWorkDone()` returns `Promise<undefined>` resolving when
all prior submitted work completes.

**Anti-pattern**: forgetting `passEncoder.end()` before `encoder.finish()` — finishing
an encoder with an open pass throws. Also: reusing a `GPUCommandBuffer` after submission
(command buffers are single-use; each frame needs a fresh encoder and buffer).

## 8. Canvas Context

`const context = canvas.getContext("webgpu")` returns a `GPUCanvasContext` (independent
of the device — the explainer notes any context can later be used with any device).
`context.configure(config)` takes a `GPUCanvasConfiguration`: `device` (required),
`format` (required), `usage` (default `RENDER_ATTACHMENT`), `viewFormats`, `colorSpace`
(`"srgb"` | `"display-p3"`), `toneMapping`, `alphaMode` (`"opaque"` (default) |
`"premultiplied"`). `format` should come from `navigator.gpu.getPreferredCanvasFormat()`.

`context.getCurrentTexture()` returns the `GPUTexture` to render into for the current
frame — call it **once per frame, fresh**, never cached across frames. Calling it before
`configure()` throws `InvalidStateError`. `context.unconfigure()` detaches the device.

**Canvas resize**: setting `canvas.width`/`canvas.height` resizes the swap-chain
textures; `getCurrentTexture()` on the next frame returns a texture at the new
dimensions. The recommended pattern is a `ResizeObserver` that clamps the new size to
`device.limits.maxTextureDimension2D` and updates `canvas.width`/`canvas.height`.
**Anti-pattern**: caching `context.getCurrentTexture()` or its view across frames — the
texture is only valid for the frame it was obtained in and becomes invalid after the
canvas composites. Another: setting CSS size but not the `width`/`height` attributes,
causing a blurry upscale.

## 9. Memory Model / Alignment

WebGPU has strict alignment rules that are the single largest source of validation
errors. Verified rules:

- **Buffer size**: must be a multiple of 4 when `mappedAtCreation: true`.
- **`queue.writeBuffer`**: `bufferOffset` and `size` must each be multiples of 4.
- **`mapAsync` / `getMappedRange`**: `offset` must be a multiple of 8, `size` a multiple of 4.
- **Dynamic buffer binding offsets**: must be multiples of `minUniformBufferOffsetAlignment`
  (256) for uniform buffers and `minStorageBufferOffsetAlignment` (256) for storage
  buffers. These are `minimum`-class limits — an adapter may report 256 and never lower.
- **`bytesPerRow`** in buffer↔texture copies: must be a multiple of **256**. This is the
  "256-byte row pitch" rule and affects `copyBufferToTexture`/`copyTextureToBuffer` and
  `writeTexture`. A 100×100 RGBA8 texture has 400 bytes per logical row, so the buffer
  must use `bytesPerRow = 512` (next multiple of 256) with 112 bytes of padding per row.
- **Texel-block origin**: `origin.x`/`origin.y` in copies must be multiples of the
  format's texel block size.

**Anti-pattern (the classic)**: allocating a readback buffer sized `width * height * 4`
and copying a texture into it with `bytesPerRow = width * 4`. If `width * 4` is not a
multiple of 256 the copy fails validation. The fix: round `bytesPerRow` up to the next
256-byte multiple and size the buffer as `paddedBytesPerRow * height`, then strip the
padding on the CPU after mapping. The WGSL-side struct layout rules (std140-like uniform
alignment) are device-side and out of scope for this host-side fragment, but they
interact: a uniform struct that is 192 bytes on the WGSL side still needs a 256-byte
stride when used with dynamic offsets.

---

## Newly Discovered Sub-Topics

API areas worth a dedicated skill that are NOT already in the masterplan raw inventory:

1. **`webgpu-syntax-samplers`** — `createSampler`, `GPUSamplerDescriptor` (address modes,
   filters, `maxAnisotropy`, comparison samplers). The masterplan folds samplers loosely
   into `webgpu-syntax-textures`, but sampler/binding-type matching (`filtering` vs
   `non-filtering` vs `comparison`) is a distinct, error-prone surface.
2. **`webgpu-syntax-query-sets`** — `device.createQuerySet({ type, count })`,
   `"occlusion"` and `"timestamp"` query types, `resolveQuerySet`, `QUERY_RESOLVE` buffer
   usage, and `timestampWrites` on render/compute passes. Currently only referenced
   indirectly via the `timestamp-query` feature.
3. **`webgpu-syntax-external-texture`** — `importExternalTexture` from `HTMLVideoElement`
   and `VideoFrame`, `GPUExternalTexture` lifetime (expires per task), and the
   `externalTexture` bind-group entry. Distinct because external textures have unusual
   single-frame lifetime semantics.
4. **`webgpu-core-workers`** — WebGPU in Web Workers / OffscreenCanvas: `WorkerNavigator.gpu`,
   transferring `OffscreenCanvas`, and which contexts are unsupported (service workers).
   Cross-cutting and not covered by `webgpu-core-architecture`.
5. **`webgpu-impl-readback`** — a focused workflow skill on the staging-buffer GPU→CPU
   readback pattern, including the 256-byte `bytesPerRow` padding/stripping logic. This
   is the most common real-world correctness trap and deserves its own end-to-end skill
   rather than being scattered across buffer and copy skills.

---

## Verified Sources

All URLs below were fetched and verified on 2026-05-20.

- https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API
- https://www.w3.org/TR/webgpu/
- https://www.w3.org/TR/webgpu/#buffer-mapping
- https://www.w3.org/TR/webgpu/#gpuqueue
- https://www.w3.org/TR/webgpu/#limits
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createBuffer
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createTexture
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createBindGroupLayout
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createRenderPipeline
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createComputePipeline
- https://developer.mozilla.org/en-US/docs/Web/API/GPUCommandEncoder/beginRenderPass
- https://developer.mozilla.org/en-US/docs/Web/API/GPUCommandEncoder/copyBufferToTexture
- https://developer.mozilla.org/en-US/docs/Web/API/GPUCanvasContext/configure
- https://developer.mozilla.org/en-US/docs/Web/API/GPUCanvasContext/getCurrentTexture
- https://gpuweb.github.io/gpuweb/explainer/
- https://developer.chrome.com/blog/new-in-webgpu-120
- https://webgpu.github.io/webgpu-samples/

# Vooronderzoek : WebGPU

> Status : Phase 2 complete
> Generated : 2026-05-19 | Research completed : 2026-05-20
> Method : 3 parallel opus research agents, all content verified via WebFetch against
> SOURCES.md approved URLs (W3C WebGPU spec, W3C WGSL spec, gpuweb editor's drafts, MDN,
> Chrome WebGPU blog/docs). 36 WebFetch calls total.

## Version Baseline (corrected by research)

| Browser | WebGPU support | Notes |
|---------|---------------|-------|
| Chrome / Edge | 113+ desktop, 121+ Android | Dawn backend, leads feature rollout. shader-f16 (120), multi-draw-indirect experimental (131), subgroups (134), subgroup_id/num_subgroups (144), subgroup_uniformity (145) |
| Safari / WebKit | 26.0+ desktop and iOS | Shipped mid-2025. **Masterplan's "Safari 18" label was wrong** : WebGPU shipped in the Safari 26 / iOS 26 family. Versions 26.0-26.5 = partial (optional features lag) |
| Firefox | 141+ (Windows first, July 2025) | wgpu backend. caniuse reports still disabled-by-default through 153 on non-Windows desktop and Android |

**Action for Phase 3**: correct the version string in masterplan, REQUIREMENTS, and
CLAUDE.md from "Safari 18" to "Safari 26+". Skills must annotate feature-gated APIs.

## Consolidated Newly Discovered Sub-Topics

Research surfaced 17 sub-topics NOT in the Phase 1 raw masterplan. Phase 3 refinement
decides MERGE / ADD / DROP per item.

| # | Proposed skill | Source fragment | Refinement signal |
|---|----------------|-----------------|-------------------|
| 1 | webgpu-syntax-samplers | api-surface | Sampler/binding-type matching is error-prone : likely ADD or fold into textures |
| 2 | webgpu-syntax-query-sets | api-surface | occlusion + timestamp queries : merge with timestamp-profiling |
| 3 | webgpu-syntax-external-texture | api-surface | Unusual single-frame lifetime : likely ADD |
| 4 | webgpu-core-workers | api-surface | WebGPU in Web Workers / OffscreenCanvas |
| 5 | webgpu-impl-readback | api-surface | Staging-buffer GPU to CPU readback + 256-byte padding |
| 6 | webgpu-wgsl-memory-layout | wgsl | std140-like layout, vec3 16-byte trap : strong ADD candidate |
| 7 | webgpu-wgsl-uniformity | wgsl | Uniform control flow, derivative_uniformity diagnostics |
| 8 | webgpu-wgsl-const-override | wgsl | const / override / pipeline constants |
| 9 | webgpu-wgsl-textures-samplers | wgsl | WGSL texture/sampler handle types per stage |
| 10 | webgpu-wgsl-enable-directives | wgsl | enable / requires / diagnostic, feature gating |
| 11 | webgpu-impl-render-bundles | advanced | Encode-time validation, replay : strong ADD candidate |
| 12 | webgpu-impl-gpu-driven-rendering | advanced | Compute culling + indirect + bundles |
| 13 | webgpu-wgsl-subgroups | advanced | Subgroup builtins, feature-detection sensitive |
| 14 | webgpu-core-compatibility-mode | advanced | featureLevel "compatibility" tier |
| 15 | webgpu-impl-mipmap-generation | advanced | No automatic mipmaps : recurring port pitfall |
| 16 | webgpu-impl-buffer-upload-strategies | advanced | writeBuffer vs mappedAtCreation vs staging ring |
| 17 | webgpu-impl-timestamp-profiling | advanced | timestamp-query + GPUQuerySet profiling |

---

The three research fragments follow verbatim. Source files preserved in
`docs/research/fragments/`.

---

# PART A : Host-Side WebGPU API Surface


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

---

# PART B : WGSL Shader Language


> Phase 2 research fragment for the WebGPU Claude Skill Package.
> Scope: WGSL (WebGPU Shading Language) ONLY — the device-side shader language.
> The host-side JavaScript/TypeScript WebGPU API is researched in separate fragments.
> Verification date: 2026-05-20. All syntax verified via WebFetch against the W3C WGSL
> specification (https://www.w3.org/TR/WGSL/), the editor's draft, and MDN.
> Version baseline: WGSL is the shading language of WebGPU 1.0-stable. Implementations:
> Chrome 113+, Safari 18+, Firefox 141+.

---

## 1. Types

WGSL is statically typed. Every expression has a type known at shader-creation time.

**Scalar types.** `bool`, `i32` (signed 32-bit), `u32` (unsigned 32-bit), `f32` (IEEE
32-bit float), and `f16` (IEEE 16-bit float). Literals carry a suffix that fixes the
concrete type: `42i` is `i32`, `42u` is `u32`, `1.5f` is `f32`, `1.5h` is `f16`. An
unsuffixed literal is an *abstract numeric type* — `AbstractInt` for `42`, `AbstractFloat`
for `1.5`. Abstract types are implicitly converted ("materialized") to a concrete type
at the point of use; `let x = 1;` becomes `i32` once assigned. `f16` is gated: the shader
must begin with the directive `enable f16;`, AND the `GPUDevice` must be created with the
`shader-f16` feature. Using an `h` suffix without the enable directive is a
shader-creation error.

**Vector types.** `vecN<T>` where N is 2, 3, or 4 and T is a scalar: `vec2<f32>`,
`vec3<i32>`, `vec4<u32>`. WGSL also provides predeclared aliases: `vec3f` = `vec3<f32>`,
`vec4u` = `vec4<u32>`, `vec2i`, `vec3h`, etc. Constructors infer the element type:
`vec3(1.0, 2.0, 3.0)` yields `vec3<f32>`.

**Matrix types.** `matCxR<T>` — C columns, R rows, T must be a floating-point type. All
nine sizes from `mat2x2` to `mat4x4` exist. Matrices are stored column-major as an array
of C column vectors of length R. Aliases like `mat4x4f` exist.

**Array types.** Fixed-size: `array<f32, 16>`. Runtime-sized arrays (`array<f32>`, no
count) are allowed ONLY as the last member of a struct in the `storage` address space;
their length is queried with `arrayLength(&ptr)`.

**Structs.** `struct Light { position: vec3f, color: vec3f, }`. Members may carry layout
attributes (`@align`, `@size`) and IO attributes (`@location`, `@builtin`).

**Atomic types.** `atomic<i32>` and `atomic<u32>` only. They are only valid in the
`workgroup` or `storage` address spaces and may only be accessed via atomic builtins.

**Type aliases.** `alias RGB = vec3<f32>;` (the keyword is `alias`, not `type`).

**Anti-pattern:** declaring `array<f32>` (runtime-sized) inside a `function`/`private`/
`uniform` variable — it is a shader-creation error; runtime arrays live only in storage
buffers. A second mistake: assuming `42` and `42u` are interchangeable in a `u32` context
without conversion when both sides are already concrete.

## 2. Declarations and operators

Four declaration forms exist. `var` declares a mutable variable in memory:
`var<address_space, access_mode> name : type = init;`. At module scope an address space
is required (except `private` which is the default); inside a function, `var x = 0;`
defaults to `function`. `let name = value;` is an immutable, block-scoped binding to a
runtime value. `const name = expr;` is a compile-time constant whose initializer must be
a const-expression. `override name : type = default;` declares a pipeline-overridable
constant, settable from the host at pipeline creation; it may carry `@id(n)` to give it a
stable numeric id.

**Operators.** Arithmetic `+ - * / %`; comparison `== != < > <= >=` (return `bool` or
`vecN<bool>` componentwise); logical `&& || !` (scalar `bool`, short-circuiting); bitwise
`& | ^ ~ << >>`; assignment `= += -= *= /= %= &= |= ^= <<= >>=`. The increment/decrement
statements `i++;` and `i--;` exist as statements (not expressions). The phony assignment
`_ = expr;` evaluates an expression and discards it (useful to satisfy `@must_use`).
Precedence, highest to lowest: postfix (call, subscript, member) > unary
(`! ~ - * &`) > multiplicative > additive > shift > relational > equality > `&` > `^` >
`|` > `&&` > `||`. WGSL deliberately requires parentheses to mix `&`/`|`/`^` with shifts.

**Swizzling.** Vectors support component access with `.xyzw` OR `.rgba` (the two sets may
not be mixed in one swizzle): `v.x`, `v.xy`, `v.wzyx`, `v.rgb`. Swizzles of 1 component
yield a scalar; 2–4 yield a vector; components may repeat in a read (`v.xxxx`) but not in
an assignment target.

**Anti-pattern:** relying on `&&` to short-circuit a *side-effecting* call placed in a
`var` initializer where uniform control flow matters — and writing `v.xr` (mixed sets),
which is a compile error.

## 3. Control flow

`if` / `else if` / `else` — the condition must be a scalar `bool`; braces are mandatory.
`switch` selects on an `i32` or `u32` selector: `switch x { case 0, 1: { ... } case 2:
{ ... } default: { ... } }`. A `default` clause is **mandatory**. There is no
fall-through — each case body runs in isolation; multiple selector values are listed
comma-separated. `loop { ... }` is the primitive iteration construct and may contain a
trailing `continuing { ... }` block executed before each next iteration; the
`continuing` block may end with `break if (condition);` which is the structured way to
exit a `loop`. `for (init; cond; update) { ... }` and `while (cond) { ... }` are
sugar over `loop`. `break` exits a loop or switch; `continue` jumps to the `continuing`
block (or loop top). `return [expr];` exits a function. `discard;` is a fragment-stage
statement that demotes the invocation: no further memory writes or color/depth outputs
occur, but the invocation keeps running so derivatives stay valid.

**Anti-pattern:** omitting the `default:` in a `switch` (shader-creation error), or
expecting C-style fall-through between `case` labels. Another mistake: calling `discard`
from a `@compute` or `@vertex` entry point — `discard` is fragment-only.

## 4. Functions

`fn name(p1: T1, p2: T2) -> RetType { ... }`. Parameters are **always passed by value**;
to mutate caller memory pass a pointer (`ptr<function, f32>`) and use `&`/`*`. Every
non-void control path must `return` a value of the declared type. **Recursion is
forbidden** — the static call graph must be acyclic; a cycle is a shader-creation error.
Entry points are functions marked `@vertex`, `@fragment`, or `@compute`; they may not be
called from other WGSL code. `@must_use` on a function forces callers to consume the
return value (or explicitly `_ =` it), otherwise a diagnostic fires. There is **no
user-declarable `const fn`**: const-evaluation is a property of certain *built-in*
functions and of expressions built only from const operands; users cannot annotate their
own functions as const-evaluable. Attributes valid on a function: stage attributes,
`@workgroup_size`, `@must_use`, `@diagnostic`. Attributes valid on parameters and the
return type: `@builtin`, `@location`, `@interpolate`, `@invariant`.

**Anti-pattern:** writing two entry points that recursively call each other, or trying
to call a `@fragment` function as a helper. Also: declaring `@const fn` expecting
user-level const functions — not supported in WGSL 1.0.

## 5. Attributes

Attributes use `@name` or `@name(args)` syntax. Stage: `@vertex`, `@fragment`,
`@compute` mark entry points. IO: `@location(n)` assigns a user IO slot on a parameter
or return member; `@builtin(name)` binds a builtin value. Resource binding: `@group(g)`
+ `@binding(b)` on module-scope resource variables identify the bind-group slot.
`@workgroup_size(x[, y[, z]])` on a `@compute` function sets the workgroup grid; missing
values default to 1; arguments may be `override` constants. Layout: `@align(n)` (power
of two) sets a struct member's minimum alignment; `@size(n)` sets its minimum byte size
(adds trailing padding). `@interpolate(type[, sampling])` controls varying interpolation
— `type` is `perspective`, `linear`, or `flat`; `sampling` is `center`, `centroid`,
`sample`, `first`, or `either` (`first`/`either` apply to `flat`). `@invariant` on a
vertex `@builtin(position)` output forces bit-identical results across pipelines.
`@id(n)` gives an `override` a numeric pipeline-constant id. `@must_use` is described in
§4.

**Anti-pattern:** forgetting `@interpolate(flat)` on an *integer* inter-stage variable —
integers cannot be interpolated and require `flat`, otherwise it is a shader-creation
error. Another: putting `@location` and `@builtin` on the same member.

## 6. Builtin values

`@builtin(name)` declares an input or output bound to a system value. Verified table:

| Builtin | Stage | Direction | Type |
|---|---|---|---|
| `vertex_index` | vertex | input | `u32` |
| `instance_index` | vertex | input | `u32` |
| `position` | vertex | output | `vec4<f32>` |
| `position` | fragment | input | `vec4<f32>` |
| `clip_distances` | vertex | output | `array<f32, N>` |
| `front_facing` | fragment | input | `bool` |
| `frag_depth` | fragment | output | `f32` |
| `sample_index` | fragment | input | `u32` |
| `sample_mask` | fragment | input/output | `u32` |
| `local_invocation_id` | compute | input | `vec3<u32>` |
| `local_invocation_index` | compute | input | `u32` |
| `global_invocation_id` | compute | input | `vec3<u32>` |
| `workgroup_id` | compute | input | `vec3<u32>` |
| `num_workgroups` | compute | input | `vec3<u32>` |
| `subgroup_invocation_id` | compute/fragment | input | `u32` |
| `subgroup_size` | compute/fragment | input | `u32` |

Example:

```wgsl
struct VSOut {
  @builtin(position) clip_pos : vec4f,
  @location(0) uv : vec2f,
}
@vertex fn vs(@builtin(vertex_index) vi : u32) -> VSOut { ... }
```

`clip_distances` requires the `clip-distances` feature; `subgroup_*` requires the
`subgroups` feature (Chrome support is most mature here; Safari/Firefox lag). The vertex
`@builtin(position)` is in clip space (the host divides by `w`). `frag_depth` is only
meaningful when the depth-stencil state writes depth.

**Anti-pattern:** writing to `@builtin(frag_depth)` while expecting early-Z optimization —
explicit depth output disables early depth testing. Another: assuming `instance_index`
starts at the draw's `firstInstance` (it does include that base offset).

## 7. Builtin functions

**Math/numeric:** `abs`, `clamp`, `min`, `max`, `floor`, `ceil`, `round`, `trunc`,
`fract`, `sign`, `mix`, `step`, `smoothstep`, `saturate`, `fma`, `pow`, `sqrt`,
`inverseSqrt`, `exp`, `exp2`, `log`, `log2`, `modf`, `frexp`, `ldexp`, `quantizeToF16`.
**Trigonometric:** `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `sinh`, `cosh`,
`tanh`, `asinh`, `acosh`, `atanh`, `degrees`, `radians`.
**Geometric/vector:** `dot`, `cross`, `length`, `distance`, `normalize`, `reflect`,
`refract`, `faceForward`.
**Matrix:** `transpose`, `determinant`.
**Integer/bit:** `countOneBits`, `countLeadingZeros`, `countTrailingZeros`,
`firstLeadingBit`, `firstTrailingBit`, `extractBits`, `insertBits`, `reverseBits`,
`dot4U8Packed`, `dot4I8Packed`.
**Texture:** `textureSample`, `textureSampleLevel`, `textureSampleBias`,
`textureSampleGrad`, `textureSampleCompare`, `textureSampleCompareLevel`,
`textureSampleBaseClampToEdge`, `textureLoad`, `textureStore`, `textureDimensions`,
`textureNumLayers`, `textureNumLevels`, `textureNumSamples`, `textureGather`,
`textureGatherCompare`. `textureSample` (and bias/compare/gather without an explicit
level) computes derivatives implicitly, so it is restricted to the **fragment stage** and
must run in *uniform control flow*. From `@vertex`/`@compute` you must use
`textureSampleLevel` or `textureLoad` instead.
**Atomic:** `atomicLoad`, `atomicStore`, `atomicAdd`, `atomicSub`, `atomicMax`,
`atomicMin`, `atomicAnd`, `atomicOr`, `atomicXor`, `atomicExchange`,
`atomicCompareExchangeWeak`. Atomic pointers must target `workgroup` or `storage` memory
with `read_write` access.
**Derivatives:** `dpdx`, `dpdy`, `fwidth` and their `Coarse`/`Fine` variants —
**fragment stage only**.
**Synchronization:** `workgroupBarrier`, `storageBarrier`, `textureBarrier`,
`workgroupUniformLoad` — **compute stage only**; must execute in uniform control flow.
**Pack/unpack:** `pack4x8snorm`, `pack4x8unorm`, `pack4xI8`, `pack4xU8`,
`pack2x16snorm`, `pack2x16unorm`, `pack2x16float` (each `u32` packed) plus the `unpack*`
inverses.

**Anti-pattern:** calling `textureSample` inside an `if` whose condition varies per
invocation (non-uniform control flow) — a diagnostic / error; sample with an explicit
level or hoist the sample out. Calling `workgroupBarrier` inside divergent control flow
is undefined and a uniformity violation.

## 8. Address spaces and memory model

WGSL has six address spaces. `function` — local `var`s, per-invocation, `read_write`,
not host-shareable. `private` — module-scope per-invocation `var`s, `read_write`, the
default when none is given. `workgroup` — shared across one compute workgroup,
`read_write`, zero-initialized, not host-shareable. `uniform` — host-supplied read-only
buffer bindings, `read` only, host-shareable. `storage` — host buffer bindings, access
`read` or `read_write` (write-only is not a WGSL declaration mode), host-shareable.
`handle` — textures and samplers, `read`, not host-shareable.

Pointers: `ptr<address_space, store_type, access_mode>`. Formed with `&var`, dereferenced
with `*ptr`. A pointer parameter lets a helper mutate caller memory.

**Layout rules.** Each type has an `AlignOf` and `SizeOf`. Scalars: `i32`/`u32`/`f32`
align 4, size 4; `f16` align 2, size 2. `vec2<f32>` align 8; `vec3<f32>` and `vec4<f32>`
align **16** (a `vec3` has size 12 but alignment 16 — the classic "vec3 occupies vec4
space" trap). A struct's alignment is the max of its members' alignments; each member is
placed at the next offset satisfying its alignment; the struct's size is rounded up to
its alignment. `matCxR<f32>` is laid out as C columns each aligned like `vecR`.

**Uniform address space constraint.** Beyond the base rules, a type used in `uniform`
must satisfy: every array's element stride is a multiple of **16 bytes**, and a struct
member that is itself a struct/array starts at a 16-byte multiple. `RoundUp(16, n)` is
applied to array element strides. This mirrors the std140 GLSL rule and exists because
many GPUs fetch uniform memory in 16-byte registers. Practically: `array<f32, 4>` in a
uniform buffer is NOT 16 bytes — each `f32` is padded to a 16-byte stride (64 bytes
total). Use `array<vec4<f32>, N>` or explicit `@align(16)`/`@size(16)` to control it.

**Anti-pattern (the single most common WGSL bug):** a host-side struct
`{ a: f32, b: vec3f }` mapped to a WGSL `uniform` struct without accounting for `vec3f`'s
16-byte alignment — `b` lands at offset 16, not 4, so the JS-side `Float32Array` writes
to the wrong offsets and the shader reads garbage. Always compute offsets from the WGSL
alignment rules, or pad explicitly.

## 9. Shader stages in depth

**`@vertex`.** Inputs are vertex attributes via `@location(n)` parameters (matched to the
`GPUVertexBufferLayout`) plus `@builtin(vertex_index)` / `@builtin(instance_index)`.
Output must include `@builtin(position): vec4f` in clip space; additional `@location`
members become inter-stage varyings, interpolated by the rasterizer before reaching the
fragment shader. Integer varyings MUST be `@interpolate(flat)`. `@invariant` on the
position output guarantees bit-stable transforms across pipelines (needed for multi-pass
depth equality).

**`@fragment`.** Input is the interpolated varying struct; `@builtin(position)` here is
the framebuffer-space pixel coordinate, `@builtin(front_facing): bool` and
`@builtin(sample_index): u32` are available. Outputs are one or more `@location(n)`
color targets (MRT — multiple render targets, one `@location` per color attachment),
optionally `@builtin(frag_depth): f32` to override depth, and `@builtin(sample_mask)` to
control coverage. Sample-rate shading is triggered when a shader reads `sample_index` or
declares `@interpolate(perspective, sample)`. `discard` aborts output for the invocation.

**`@compute`.** Requires `@compute @workgroup_size(x, y, z)` — omitting `@workgroup_size`
is a shader-creation error. The three id builtins relate as:
`global_invocation_id = workgroup_id * workgroup_size + local_invocation_id`.
`local_invocation_index` is the linearized form of `local_invocation_id`.
`num_workgroups` is the dispatch grid passed to `dispatchWorkgroups`. `var<workgroup>`
declares shared memory for the workgroup; `atomic<T>` in `workgroup`/`storage` plus
`workgroupBarrier`/`storageBarrier` coordinate invocations. Workgroup memory is
zero-initialized by the implementation, but cross-invocation visibility still requires a
barrier in uniform control flow.

**Cross-browser notes.** Core WGSL 1.0 is consistent across Chrome 113+, Safari 18+, and
Firefox 141+. Differences are in *optional features*: `shader-f16` (`enable f16;`) is
broadly available in Chrome and recent Safari/Firefox but must always be both enabled in
WGSL and requested on the device; `subgroups` builtins are most complete in Chrome;
`clip-distances` is newer and not universally present. Always feature-detect on the
adapter before emitting an `enable` directive.

**Anti-pattern:** a `@compute` entry point without `@workgroup_size` (hard error); and
reading `var<workgroup>` written by other invocations without a `workgroupBarrier`
between the write and the read (data race, garbage results).

## Newly Discovered Sub-Topics

WGSL areas worth a dedicated skill that are NOT explicit in the masterplan raw inventory:

- **`webgpu-wgsl-memory-layout`** — std140-like uniform/storage layout, `@align`/`@size`,
  the `vec3` 16-byte trap, host/shader offset matching. Currently folded into
  `webgpu-core-memory-model`, but the WGSL-side rules (alignment of every type, runtime
  arrays, `arrayLength`) are large enough to deserve a focused shader-language skill.
- **`webgpu-wgsl-uniformity`** — uniform control flow, the `derivative_uniformity` and
  related diagnostics, why `textureSample`/`workgroupBarrier`/`dpdx` must be uniform,
  and the `@diagnostic` directive to tune severity. This is a frequent real-world error
  source not captured by the current six WGSL topics.
- **`webgpu-wgsl-const-override`** — the const / override / pipeline-overridable-constant
  system, `@id`, the abstract-numeric-type materialization rules, and how `override`
  values flow from the host into `@workgroup_size`.
- **`webgpu-wgsl-textures-samplers`** — the full set of texture/sampler handle types
  (`texture_2d`, `texture_depth_2d`, `texture_storage_2d<format,access>`,
  `texture_external`, `sampler_comparison`) and which builtin is legal per stage. Texture
  handling is currently spread thin across `webgpu-wgsl-builtins`.
- **`webgpu-wgsl-enable-directives`** — `enable`/`requires`/`diagnostic` directives,
  feature gating of `f16`, `subgroups`, `clip-distances`, and host-side coupling to
  `GPUDevice` features.

## Verified Sources

All fetched and verified on 2026-05-20:

- https://www.w3.org/TR/WGSL/ — W3C WGSL specification (types, declarations, operators,
  control flow, functions, attributes, builtin values, builtin functions, address spaces,
  memory layout, shader stages). Fetched multiple times for distinct sections.
- https://gpuweb.github.io/gpuweb/wgsl/ — WGSL editor's draft (declarations/operators,
  texture and sampler handle types, storage texture format/access syntax).
- https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API — MDN WebGPU API overview
  (WGSL shader-stage overview, entry-point example, attributes).
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/createShaderModule — MDN
  shader module creation (`code` parameter, compilation hints, `enable f16;` + the
  `shader-f16` device-feature coupling).

Note: https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API/WGSL returned HTTP 404
(no such MDN page exists); the WebGPU API overview page was used for the MDN-side WGSL
coverage instead.

---

# PART C : Advanced Workflows and Errors


> Phase 2 deep research. Scope : advanced rendering/compute workflows, error handling,
> debugging, performance, cross-browser behavior. Verified via WebFetch against
> SOURCES.md approved URLs on 2026-05-20.
> Versions targeted : WebGPU 1.0-stable. Chrome 113+, Safari 18+ (full support 26.0+),
> Firefox 141+ (note : caniuse reports Firefox still disabled by default through 153 on
> desktop; see Cross-Browser section for the precise picture).

---

## 1. Render Targets

A render pass writes into attachments declared on the `GPURenderPassDescriptor` passed to
`commandEncoder.beginRenderPass(descriptor)`. The `colorAttachments` array holds one entry
per color target. Each entry requires `view` (a `GPUTextureView`), `loadOp`, and `storeOp`.
`loadOp` is `"clear"` (the attachment is initialised to `clearValue` at pass start) or
`"load"` (existing contents are preserved). `storeOp` is `"store"` (results are written
back to the texture) or `"discard"` (results are thrown away, useful for transient depth).
`clearValue` is an RGBA dictionary or array and is only consumed when `loadOp` is `"clear"`.

The canvas color attachment is obtained per frame via
`context.getCurrentTexture().createView()`. A NEW texture is returned every call, so the
view must be created fresh each frame and NEVER cached across frames.

Multiple render targets (MRT) are expressed simply by adding more entries to
`colorAttachments`; the fragment shader writes to each via `@location(0)`,
`@location(1)`, etc. The pipeline's `fragment.targets` array length and formats MUST match
the attachments exactly.

The optional `depthStencilAttachment` carries `view`, `depthClearValue`,
`depthLoadOp`/`depthStoreOp`, and `stencilClearValue`, `stencilLoadOp`/`stencilStoreOp`.
Depth formats are `depth16unorm`, `depth24plus`, `depth24plus-stencil8`, `depth32float`,
and `depth32float-stencil8`. `depth24plus` is the portable default for a pure depth buffer.

MSAA: create a color texture with `sampleCount: 4`, set the same `sampleCount` in the
render pipeline's `multisample` state, and supply `resolveTarget` (a single-sample view)
on the color attachment. The GPU resolves the multisampled buffer into the resolve target.
`sampleCount` of 1 and 4 are the only universally supported values.

ANTI-PATTERN: caching `getCurrentTexture()` or its view across frames. WHY it fails: the
swap-chain rotates textures; a stale view targets a texture that is no longer the
presentable one, producing a black canvas or a validation error that the texture is
already in use.

---

## 2. Multi-Pass Rendering

Multi-pass rendering chains several render passes within one or more command encoders,
where earlier passes write to intermediate (offscreen) render textures that later passes
sample. Each intermediate texture is created with
`GPUTextureUsage.RENDER_ATTACHMENT | GPUTextureUsage.TEXTURE_BINDING` so it can be both a
render target and a sampled input.

Post-processing chains: render the scene to an offscreen RGBA texture, then run one or more
full-screen quad passes (bloom, tone-mapping, FXAA) that sample the previous result and
write the next, finally presenting to the canvas. Ping-pong buffers (two textures swapped
each pass) avoid read-write hazards because WebGPU forbids sampling a texture while it is
bound as a render attachment in the same pass.

Deferred shading: a geometry pass renders a G-buffer using MRT (albedo, normal, position
or depth, material parameters) into multiple color attachments in a single pass. A
lighting pass then samples all G-buffer textures in a full-screen pass. The official
`deferredRendering` sample demonstrates this exact split.

Shadow mapping: a first pass renders scene depth from the light's point of view into a
depth-only texture (`depthStencilAttachment` with no color attachments). The main pass
binds that depth texture with a comparison sampler (`type: "comparison"` in the bind
group layout) and uses `textureSampleCompare` in WGSL.

ANTI-PATTERN: sampling a texture in the same render pass that still has it bound as a
color or depth attachment. WHY it fails: WebGPU validation rejects a bind group containing
a resource that is simultaneously a writable attachment of the active pass, because the
read/write ordering is undefined. The fix is to split into two passes or ping-pong.

---

## 3. Instancing and Indirect Draws

Instanced drawing reuses one mesh many times. `draw(vertexCount, instanceCount,
firstVertex, firstInstance)` and `drawIndexed(indexCount, instanceCount, firstIndex,
baseVertex, firstInstance)` take `instanceCount` directly. Per-instance data lives either
in a vertex buffer whose `GPUVertexBufferLayout.stepMode` is `"instance"`, or in a storage
buffer indexed by `@builtin(instance_index)` in the vertex shader.

Indirect draws read their parameters from a GPU buffer instead of from JavaScript, enabling
GPU-driven rendering. The buffer must be created with `GPUBufferUsage.INDIRECT` (commonly
`COPY_DST | INDIRECT`). `indirectOffset` MUST be a multiple of 4.

Exact memory layouts (all values are `u32`, tightly packed, little-endian):

- `drawIndirect(buffer, offset)` : 4 values, 16 bytes :
  `vertexCount, instanceCount, firstVertex, firstInstance`.
- `drawIndexedIndirect(buffer, offset)` : 5 values, 20 bytes :
  `indexCount, instanceCount, firstIndex, baseVertex, firstInstance`.
- `dispatchWorkgroupsIndirect(buffer, offset)` : 3 values, 12 bytes :
  `workgroupCountX, workgroupCountY, workgroupCountZ`.

A non-zero `firstInstance` in an indirect draw requires the `indirect-first-instance`
feature; without it the value is forced to a no-op rather than throwing. Chrome 131+ adds
experimental `multiDrawIndirect()` and `multiDrawIndexedIndirect()` for issuing many draws
from one command, useful for large scenes and particle systems.

ANTI-PATTERN: writing only `vertexCount` and `instanceCount` into a `drawIndirect` buffer
and leaving the remaining bytes uninitialised, or using a 20-byte stride for a non-indexed
draw. WHY it fails: the GPU reads exactly 16 bytes; garbage in `firstVertex`/`firstInstance`
produces out-of-range vertex fetches, corrupt geometry, or a validation error.

---

## 4. Async Patterns

WebGPU is asynchronous by design. `mapAsync(mode, offset, size)` returns a
`Promise<undefined>` and transitions the buffer through a three-state lifecycle exposed by
the `buffer.mapState` property: `"unmapped"` (GPU-owned, initial), `"pending"` (after
`mapAsync` is called, before the promise resolves), and `"mapped"` (CPU-owned, GPU commands
on it are forbidden). `offset` must be a multiple of 8, `size` a multiple of 4. After
`getMappedRange()` and `unmap()`, the returned `ArrayBuffer` is detached and any typed-view
over it throws `TypeError`.

`device.queue.onSubmittedWorkDone()` returns a promise resolving after all previously
submitted work completes; promises settle in submission order. `createRenderPipelineAsync()`
and `createComputePipelineAsync()` compile shaders off the content timeline so the frame
loop is not blocked by shader compilation hitches.

The frame loop uses `requestAnimationFrame`. Each frame: update uniforms via
`queue.writeBuffer`, create a fresh command encoder, encode the render pass, call
`queue.submit`. Do NOT `await` `onSubmittedWorkDone` or `mapAsync` inside the render path,
because that introduces a GPU-CPU stall that collapses frame-pipelining and tanks frame
rate. Chrome 145 (Jan 2026) adds experimental synchronous `mapSync()` for workers behind
`--enable-features=WebGPUMapSyncOnWorkers`.

ANTI-PATTERN: calling `mapAsync` on a buffer that is already mapped or pending. WHY it
fails: WebGPU rejects the second call with a validation error ("buffer is already
mapped"); the buffer can only be re-mapped after `unmap()` returns it to `"unmapped"`.
Always check `mapState` or sequence map/unmap strictly.

---

## 5. Performance

Performance in WebGPU is mostly about minimising CPU-side command-submission cost and
state churn. Key levers:

- Workgroup-size tuning: pick `@workgroup_size` so the product is a multiple of the
  hardware subgroup width (commonly 32 or 64); 64 is a robust portable default. Too small
  wastes invocations, too large can exceed `maxComputeInvocationsPerWorkgroup` (256
  default).
- Pipeline and bind-group caching: `GPURenderPipeline`/`GPUComputePipeline` and
  `GPUBindGroup` objects are immutable and expensive to build. Create them once at load
  time and reuse; never recreate per frame.
- RenderBundles: `device.createRenderBundleEncoder({colorFormats, depthStencilFormat,
  sampleCount})` records a command subset once; `finish()` yields a `GPURenderBundle`
  replayed via `passEncoder.executeBundles([bundle])`. Validation and native translation
  happen at encode time, so replay dispatches with far less CPU work. Best for static or
  mostly-static scenes and for content drawn multiple times per frame (VR per-eye).
- Minimise state changes: sort draws by pipeline then bind group; group draws sharing
  state.
- Buffer sub-allocation: pack many small uniforms into one large buffer and use dynamic
  offsets on `setBindGroup` instead of allocating a buffer per object.
- `writeBuffer` is the safe default upload path; a 2-3 buffer staging ring is only worth
  the complexity for large per-frame uploads.

ANTI-PATTERN: rebuilding render bundles every frame to absorb new draw calls. WHY it
fails: bundle encoding still pays validation cost; rebuilding each frame negates the only
benefit (cheap replay). Bundles only pay off when replayed unchanged across frames.

ANTI-PATTERN: synchronously blocking on `mapAsync` round-trips each frame for GPU readback.
WHY it fails: it forces a full CPU-GPU sync, stalling the pipeline; use a rotating staging
buffer and read results one or two frames late instead.

---

## 6. Compute Use Cases

The compute pipeline runs a single `@compute` stage. Common patterns and the API features
each requires:

- Image processing (blur, convolution, color grading): bind the input as a sampled or
  storage texture and the output as a storage texture (`GPUTextureUsage.STORAGE_BINDING`,
  format must be storage-capable, e.g. `rgba8unorm`). Dispatch one workgroup per tile of
  pixels; use `var<workgroup>` shared memory to cache a tile and reduce texture reads.
- Particle systems: store particle state in a storage buffer (`STORAGE` usage). A compute
  pass integrates positions and velocities; the render pass then draws the same buffer as
  instanced geometry or via `@builtin(instance_index)`. Use `dispatchWorkgroupsIndirect`
  with a GPU-written count to avoid CPU readback of the live particle count.
- Physics simulation: double-buffer (ping-pong) state buffers so a frame reads buffer A
  and writes buffer B, swapping each step. Synchronise within a workgroup with
  `workgroupBarrier()` and across storage with `storageBarrier()`.
- Reduction / prefix-sum (scan): a multi-pass pattern. Each workgroup reduces a chunk into
  `var<workgroup>` memory, writes a partial result, and a second dispatch reduces the
  partials. Chrome 134+ subgroup built-ins (`subgroupAdd`, `subgroupInclusiveAdd`,
  `subgroupExclusiveAdd`) accelerate this with SIMD-level parallelism; feature-detect via
  `device.features.has("subgroups")`.

ANTI-PATTERN: reading a storage buffer written by a compute pass directly into a render
pass without ordering. WHY it fails: within one `queue.submit` the encoder establishes
ordering between passes, but mapping that buffer to the CPU in the same frame without
`onSubmittedWorkDone` reads stale data, because the GPU has not finished.

---

## 7. Render Use Cases

API-level setup for common render workloads:

- PBR material: create one uniform buffer for camera/transform matrices and one for
  material parameters (albedo, metallic, roughness). Bind albedo/normal/metallic-roughness
  textures plus a filtering sampler in a bind group. The fragment shader implements the
  cook-torrance BRDF in WGSL; no special API feature is needed beyond `sampler` and
  `texture_2d<f32>` bind group entries. Optional `shader-f16` feature lets WGSL use `f16`
  for cheaper math.
- Full-screen quad pass: the idiomatic WebGPU technique generates three vertices entirely
  in the vertex shader from `@builtin(vertex_index)` (an oversized triangle covering the
  viewport), so NO vertex buffer is bound. The fragment shader samples the input texture.
- Screen-space effects (SSAO, screen-space reflections): render scene depth and normals to
  a G-buffer (see multi-pass), then a full-screen pass samples those textures and the
  depth buffer. Bind the depth texture as `texture_depth_2d` and reconstruct position from
  depth and the inverse projection matrix.

WebGPU clip-space Z is 0 to 1 (not -1 to 1 like WebGL), and the framebuffer is Y-down
while clip space is Y-up, which affects projection matrices and any UV math ported from
WebGL.

ANTI-PATTERN: drawing a full-screen quad with a 4-vertex triangle-strip vertex buffer when
the 3-vertex shader-generated triangle is available. WHY it fails functionally it does not,
but it adds an unnecessary vertex buffer, a buffer layout, and a diagonal seam where the
two triangles meet that can cause sampling artefacts; the oversized-triangle trick is
strictly better.

---

## 8. WebGL to WebGPU Migration

The conceptual mapping (verified against Chrome's "From WebGL to WebGPU" guide):

| WebGL concept | WebGPU equivalent |
|---|---|
| Immediate-mode `gl.draw*` against global state | Record commands into a `GPUCommandEncoder`, submit a `GPUCommandBuffer` |
| Global state machine (`gl.enable`, `gl.bindX`) | Immutable `GPURenderPipeline` capturing blend, topology, depth state |
| GLSL shaders | WGSL shaders |
| Uniforms set by name (`gl.getUniformLocation`) | `GPUBindGroup` + `GPUBindGroupLayout`, index/offset based |
| Framebuffer objects (FBOs) | Render pass `colorAttachments` / `depthStencilAttachment` |
| `gl.getError()` synchronous | Asynchronous `pushErrorScope`/`popErrorScope`, `uncapturederror` |
| `gl.generateMipmap()` | Manual mipmap generation (render or compute passes) |
| Resizable buffers/textures via re-upload | Immutable size/format; recreate the resource to resize |
| Uniform buffer 64 KB limit | Storage buffers (128 MB+), storage textures for random-access writes |

Common porting pitfalls: (a) clip-space Z range changes from [-1,1] to [0,1], so
projection matrices must be rebuilt or adjusted; (b) WebGPU has no automatic mipmap
generation; (c) bind points are positional, not name-matched, so shader and bind group
layout must be kept in sync manually; (d) canvas multisampling/antialiasing is manual; (e)
errors are asynchronous and "contagious" (a failed object invalidates dependents).

ANTI-PATTERN: directly translating WebGL's per-object `bindBuffer`+`draw` loop into a
WebGPU encoder without restructuring. WHY it fails: it works but discards WebGPU's main
advantage; the CPU cost stays high. Restructure into sorted draws, reused pipelines, and
render bundles to actually gain performance.

---

## 9. Device Loss and Recovery

`GPUDevice.lost` is a read-only `Promise` that resolves (never rejects) with a
`GPUDeviceLostInfo` when the device becomes unusable. `GPUDeviceLostInfo` has `reason` and
`message`. `reason` is `"destroyed"` (the app called `device.destroy()` on purpose) or
`"unknown"` (transient: GPU process crash, driver update, hardware removed, browser
reclaiming resources). Device loss also implicitly happens when an unrecoverable
out-of-memory or internal error occurs.

The CORRECT recovery pattern:

```javascript
async function init() {
  const adapter = await navigator.gpu.requestAdapter();
  if (!adapter) throw Error("No WebGPU adapter.");
  let device = await adapter.requestDevice();

  device.lost.then((info) => {
    console.error(`Device lost: ${info.reason} : ${info.message}`);
    device = null;
    if (info.reason !== "destroyed") {
      init(); // re-request adapter + device, recreate ALL resources
    }
  });
}
```

Rules: (a) only recover when `reason !== "destroyed"`; recovering after an intentional
`destroy()` is a bug. (b) Recovery means re-requesting an adapter AND device, then
recreating EVERY GPU resource (buffers, textures, pipelines, bind groups) against the new
device, because resources are bound to the device that created them. (c) NO silent retry
loop, no try/catch-and-retry; a tight retry loop on persistent hardware failure spins
forever and hides the root cause. Surface the failure to the user if a second attempt
also fails. (d) The adapter itself may become invalid (GPU unplugged), so always
re-request the adapter rather than reusing the old one.

ANTI-PATTERN: catching device loss and immediately calling `requestDevice()` again in a
loop without checking `reason` or bounding attempts. WHY it fails: on `"destroyed"` it
fights the app's own shutdown; on a permanent hardware fault it busy-loops; either way it
masks the real problem.

---

## 10. Validation and Errors

WebGPU defines three error categories, each a `GPUError` subtype: `GPUValidationError`
(invalid API usage, the most common, e.g. mismatched bind group layout), `GPUOutOfMemoryError`
(allocation failed), and `GPUInternalError` (driver/implementation-level failure not
attributable to the app). All carry a human-readable `message`.

Error scopes capture errors on the device timeline. `device.pushErrorScope(filter)` pushes
a scope with `filter` being `"validation"`, `"out-of-memory"`, or `"internal"`. Scopes form
a LIFO stack; a scope captures only its filter's error type. `device.popErrorScope()`
returns a `Promise<GPUError | null>` resolving to the first captured error of that type or
`null`. Wrap a suspect operation between a push and a pop:

```javascript
device.pushErrorScope("validation");
const pipeline = device.createRenderPipeline(descriptor);
const error = await device.popErrorScope();
if (error) console.error("Pipeline invalid:", error.message);
```

Any error NOT captured by a scope fires the `uncapturederror` event on the device:

```javascript
device.addEventListener("uncapturederror", (e) => {
  console.error("Uncaptured:", e.error.constructor.name, e.error.message);
});
```

Errors are "contagious": an object created from an invalid descriptor becomes invalid, and
operations consuming it also fail, so the first reported error is usually the root cause.
Shader compilation has its own channel, `compilationInfo` (see Debugging).

ANTI-PATTERN: relying solely on `uncapturederror` to catch errors and treating it like
WebGL's `getError()`. WHY it fails: `uncapturederror` is for telemetry/last-resort logging;
it does not let you tie an error to a specific call site. For targeted diagnosis you must
bracket the suspect call with `pushErrorScope`/`popErrorScope`.

---

## 11. Debugging

WebGPU debugging tooling, in order of usefulness:

- Object labels: every descriptor accepts a `label` string, and `GPUError` messages quote
  these labels. ALWAYS label buffers, textures, pipelines, bind groups, shader modules,
  and command encoders. A label like `"shadow-depth-texture"` turns a cryptic validation
  message into an actionable one.
- Error scopes for isolation: bracket each resource-creation block (or each pass) with
  `pushErrorScope("validation")`/`popErrorScope()` to localise which operation failed.
- Shader compilation diagnostics: `shaderModule.getCompilationInfo()` returns a
  `GPUCompilationInfo` whose `messages` array holds `GPUCompilationMessage` objects with
  `type` (`"error"`/`"warning"`/`"info"`), `message`, `lineNum`, `linePos`, `offset`, and
  `length`. Always check this after `createShaderModule` to surface WGSL syntax/type
  errors with exact line and column.
- Debug groups and markers: `pushDebugGroup`/`popDebugGroup` and `insertDebugMarker` on
  encoders annotate the command stream; these names appear in GPU captures.
- Browser devtools: Chrome's DevTools surface WebGPU errors in the console.
  `chrome://gpu` reports adapter/driver status; `chrome://flags/#enable-unsafe-webgpu`
  enables experimental features.
- GPU frame captures: Dawn (Chrome's implementation) integrates with PIX on Windows and
  supports RenderDoc-style capture; debug-group names and labels make captures readable.
  Chrome 131 adds a `strictMath` shader-module developer option.

ANTI-PATTERN: shipping descriptors with no `label` and then debugging from a generic
validation message. WHY it fails: WebGPU messages reference objects by label; without
labels the implementation can only say "a texture" and you cannot tell which one, turning
a 30-second fix into a guessing game.

---

## 12. Cross-Browser Quirks

As of May 2026 (verified against caniuse and Chrome blog):

- Chrome / Edge (Dawn): full WebGPU since 113 desktop; Chrome for Android 121+ and broadly
  148+. Dawn ships the most features first (subgroups Chrome 134, multi-draw-indirect
  experimental 131, clip distances 131, `subgroup_id`/`num_subgroups` Chrome 144,
  `subgroup_uniformity` Chrome 145). The default `featureLevel: "core"` adapter exposes
  the full feature set; `"compatibility"` maps to OpenGL ES 3.1 / D3D11-class hardware
  with reduced limits.
- Safari / WebKit: full support landed in Safari 26.0 (desktop) and iOS 26.0; versions
  26.0-26.5 are reported as "partial support", meaning some optional features and formats
  lag Chrome. Safari historically required the `core-features-and-limits` feature check
  and may expose lower default limits and a different preferred canvas format, so ALWAYS
  call `navigator.gpu.getPreferredCanvasFormat()` rather than hard-coding `bgra8unorm`.
- Firefox (wgpu): WebGPU shipped enabled on Firefox 141 on Windows, but caniuse still
  reports it disabled by default through 153 on other desktop platforms and on Firefox
  for Android (150). The wgpu backend can lag on optional features (texture compression
  sets, timestamp queries) and on newest WGSL extensions.

Practical rules: feature-detect everything with `device.features.has(name)` and
`navigator.gpu.wgslLanguageFeatures.has(name)`; never assume an optional feature exists.
Default limits differ by browser and adapter, so query `adapter.limits` and request only
what you need via `requiredLimits`. Use `getPreferredCanvasFormat()` for the canvas
format. Timeline behaviour (how aggressively work is batched) differs, so never depend on
timing side effects.

ANTI-PATTERN: assuming an optional feature (e.g. `timestamp-query`, `shader-f16`,
`texture-compression-bc`) is present because it works in Chrome. WHY it fails: Safari and
Firefox expose different optional-feature sets and lower default limits; requesting an
unsupported feature in `requiredFeatures` makes `requestDevice` reject, breaking the app
on those browsers. Always negotiate features against `adapter.features`.

---

## Anti-Patterns Catalog

1. **Caching `getCurrentTexture()` across frames.** The swap-chain rotates textures each
   frame. Fix: call `context.getCurrentTexture().createView()` fresh every frame.

2. **Sampling a texture still bound as an attachment in the same pass.** Read/write
   ordering is undefined and validation rejects it. Fix: split passes or ping-pong two
   textures.

3. **`mapAsync` on an already-mapped or pending buffer.** Throws "buffer is already
   mapped" validation error. Fix: only map a buffer in `mapState === "unmapped"`; pair
   every `mapAsync` with `unmap`.

4. **Using a detached `ArrayBuffer` after `unmap()`.** `getMappedRange()`'s buffer is
   detached on `unmap()`; typed views throw `TypeError`. Fix: copy data out before
   `unmap()`.

5. **Wrong indirect buffer stride.** Using 20 bytes for `drawIndirect` (needs 16) or 16
   for `drawIndexedIndirect` (needs 20). Fix: 16 bytes / 4 u32 for non-indexed, 20 bytes /
   5 u32 for indexed, 12 bytes / 3 u32 for dispatch indirect; `indirectOffset` multiple
   of 4.

6. **Non-zero `firstInstance` in an indirect draw without `indirect-first-instance`.**
   The value is silently forced to a no-op. Fix: request the feature, or keep
   `firstInstance` zero and offset via the buffer binding.

7. **Awaiting `mapAsync` or `onSubmittedWorkDone` inside the render loop.** Forces a
   CPU-GPU stall, collapsing frame pipelining. Fix: read GPU results one or two frames
   late via a rotating staging buffer; never block the frame.

8. **Recreating pipelines or bind groups every frame.** They are immutable and expensive
   to build. Fix: build once at load time, reuse; use dynamic offsets for per-object
   uniform data.

9. **Rebuilding render bundles every frame.** Encoding pays the validation cost; rebuilding
   negates the cheap-replay benefit. Fix: build bundles for static content once, replay
   unchanged; drive variation via updated buffers and indirect draws.

10. **Silent retry loop on device loss.** A tight `requestDevice` retry loop spins forever
    on permanent failure and fights intentional shutdown. Fix: check
    `info.reason !== "destroyed"`, recreate all resources, bound the attempts, surface
    persistent failure to the user.

11. **Mismatched `sampleCount` between pipeline and attachments.** The render pipeline's
    `multisample.count` must equal the attachment texture `sampleCount`; the
    `resolveTarget` must be single-sampled with a matching format. Fix: keep the counts in
    sync; resolve target `sampleCount: 1`.

12. **Pipeline `fragment.targets` not matching `colorAttachments`.** Count and formats
    must match exactly for MRT. Fix: align the pipeline target list with the render pass
    attachment list, format for format.

13. **Hard-coding `bgra8unorm` (or `rgba8unorm`) as the canvas format.** The preferred
    format is platform-dependent (notably differs on Safari). Fix: always call
    `navigator.gpu.getPreferredCanvasFormat()`.

14. **Requesting an optional feature in `requiredFeatures` without checking
    `adapter.features`.** `requestDevice` rejects on browsers lacking it, breaking the app
    cross-browser. Fix: feature-detect and degrade gracefully.

15. **Treating `uncapturederror` as WebGL's `getError()`.** It is for telemetry and cannot
    tie an error to a call site. Fix: bracket suspect calls with
    `pushErrorScope`/`popErrorScope`.

16. **Shipping unlabeled descriptors.** Validation messages reference objects by `label`;
    without labels diagnosis is guesswork. Fix: set a meaningful `label` on every buffer,
    texture, pipeline, bind group, and shader module.

17. **Ignoring `getCompilationInfo()` after `createShaderModule`.** WGSL errors otherwise
    surface only as opaque pipeline-creation failures. Fix: inspect `compilationInfo.messages`
    for `type === "error"` with exact `lineNum`/`linePos`.

18. **Mapping a compute-output buffer to the CPU in the same frame without
    `onSubmittedWorkDone`.** Reads stale data because the GPU has not finished. Fix:
    `await queue.onSubmittedWorkDone()` (or read N frames late) before mapping.

---

## Newly Discovered Sub-Topics

Areas surfaced during research that may justify a dedicated skill beyond the masterplan
raw inventory:

- **`webgpu-impl-render-bundles`** : render bundles are deep enough (encode-time
  validation, state-reset semantics, restriction set, indirect-draw interplay, GPU-driven
  rendering) to warrant their own skill rather than a paragraph inside
  `webgpu-impl-performance`.
- **`webgpu-impl-gpu-driven-rendering`** : the combination of compute culling +
  `dispatchWorkgroupsIndirect` + `multiDrawIndirect` + render bundles is a coherent
  advanced workflow distinct from plain instancing.
- **`webgpu-core-subgroups`** or `webgpu-wgsl-subgroups` : subgroups landed across Chrome
  134-145 with multiple WGSL extensions (`subgroups`, `subgroup_id`, `subgroup_uniformity`),
  significant for reduction/scan compute skills and feature-detection sensitive.
- **`webgpu-core-compatibility-mode`** : `featureLevel: "compatibility"` and the
  `core-features-and-limits` feature represent a separate limits/feature tier worth
  explicit coverage for cross-device targeting.
- **`webgpu-impl-mipmap-generation`** : WebGPU removes automatic mipmap generation; manual
  generation (render-pass downsample chain or compute) is a recurring port pitfall
  deserving a focused skill.
- **`webgpu-impl-buffer-upload-strategies`** : `writeBuffer` vs `mappedAtCreation` vs
  staging-buffer-ring is a decision-tree topic that could be split from
  `webgpu-syntax-buffers`.
- **`webgpu-impl-timestamp-profiling`** : `timestamp-query` feature + `GPUQuerySet` for
  on-GPU profiling is a self-contained debugging/performance topic.

---

## Verified Sources

All URLs WebFetched on 2026-05-20:

- https://gpuweb.github.io/gpuweb/explainer/ — WebGPU Explainer (buffer mapping, error
  scopes, device loss model, render bundles in CPU memory).
- https://developer.mozilla.org/en-US/docs/Web/API/GPURenderPassEncoder — render pass
  encoder methods, render pass descriptor (attachments, loadOp/storeOp/clearValue,
  resolveTarget).
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/lost — `device.lost`,
  `GPUDeviceLostInfo`, `reason` values, recovery pattern.
- https://developer.mozilla.org/en-US/docs/Web/API/GPURenderPassEncoder/drawIndexedIndirect
  — indirect buffer layouts and `indirectOffset` alignment.
- https://developer.mozilla.org/en-US/docs/Web/API/GPURenderBundleEncoder —
  `createRenderBundleEncoder`, descriptor, `finish()`, restrictions, state-reset semantics.
- https://developer.mozilla.org/en-US/docs/Web/API/GPUBuffer/mapAsync — `mapAsync`
  parameters, `mapState` lifecycle, detached `ArrayBuffer`, "already mapped" error.
- https://developer.chrome.com/docs/web-platform/webgpu/troubleshooting-tips — WebGPU
  troubleshooting (adapter null, navigator.gpu undefined, secure context).
- https://developer.mozilla.org/en-US/docs/Web/API/GPUDevice/pushErrorScope —
  `pushErrorScope`/`popErrorScope`, error filters, `GPUError` subtypes, `uncapturederror`.
- https://developer.mozilla.org/en-US/docs/Web/API/GPUShaderModule/getCompilationInfo —
  `getCompilationInfo`, `GPUCompilationInfo`/`GPUCompilationMessage`.
- https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API — architecture, pipelines,
  command encoders, optional features list, compatibility mode.
- https://developer.chrome.com/blog/from-webgl-to-webgpu — WebGL-to-WebGPU conceptual
  mapping and porting pitfalls.
- https://www.w3.org/TR/webgpu/ — canvas configuration, depth formats,
  `getPreferredCanvasFormat`, multisample rules, `onSubmittedWorkDone`,
  `createRenderPipelineAsync`.
- https://developer.chrome.com/blog/new-in-webgpu-131 — Chrome 131 features (multi-draw
  indirect, clip distances, inclusive scan, `strictMath`).
- https://developer.chrome.com/blog/new-in-webgpu-145 — Chrome 145 features
  (`subgroup_uniformity`, experimental `mapSync` on workers, Dawn updates).
- https://caniuse.com/webgpu — cross-browser support status (Chrome 113+, Safari 26.0+,
  Firefox disabled-by-default through 153 on most platforms).
- https://toji.dev/webgpu-best-practices/render-bundles.html — render bundle best
  practices, state-reset, anti-patterns (cross-check only, secondary source).
- https://toji.dev/webgpu-best-practices/buffer-uploads.html — buffer upload best
  practices, staging buffer ring, `writeBuffer` default (cross-check only, secondary
  source).
- https://developer.mozilla.org/en-US/docs/Web/API/GPUComputePassEncoder/dispatchWorkgroupsIndirect
  — `dispatchWorkgroups`/`dispatchWorkgroupsIndirect`, 12-byte indirect layout.
- WebSearch (developer.chrome.com blog index) — Chrome 131-145 WebGPU feature timeline
  (subgroups Chrome 134, multi-draw-indirect, `subgroup_id`/`num_subgroups` Chrome 144).

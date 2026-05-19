# Research Fragment : Advanced WebGPU Workflows and Errors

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

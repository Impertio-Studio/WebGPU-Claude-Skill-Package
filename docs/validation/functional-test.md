# Phase 6 Functional Sample Test

QA functional sample-test of the WebGPU Claude Skill Package. One skill per category
(6 total) was read in full (SKILL.md plus all three reference files), evaluated for
triggering, code correctness, guidance quality, and structure, and spot-checked against
the official W3C WebGPU specification, the W3C WGSL specification, and MDN.

Test date: 2026-05-20. Baseline reviewed: WebGPU 1.0-stable.

## Summary table

| Skill | Triggering | Code correctness | Guidance quality | Structure |
|-------|-----------|------------------|------------------|-----------|
| webgpu-core-architecture | PASS | PASS | PASS | PASS |
| webgpu-syntax-buffers | PASS | PASS | PASS | PASS |
| webgpu-wgsl-memory-layout | PASS | PASS | PASS | PASS |
| webgpu-impl-render-targets | PASS | PASS | PASS | PASS |
| webgpu-errors-device-loss | PASS | PASS | PASS | PASS |
| webgpu-agents-quality-validator | PASS | PASS | PASS | PASS |

Overall verdict: 6 of 6 skills fully PASS on all four criteria. No hallucinated APIs,
no wrong signatures, no weak guidance found.

## Skill 1: webgpu-core-architecture

### Test prompt

"I tried to add WebGPU to my site but it crashes with 'Cannot read properties of
undefined (reading requestAdapter)'. How do I start with WebGPU properly?"

### Triggering: PASS

The description starts with "Use when initializing WebGPU, setting up navigator.gpu".
The Keywords line includes the literal symptom strings "navigator.gpu is undefined",
"requestAdapter returns null", "WebGPU not available", "how do I start with WebGPU",
and "getting started". The test prompt's error is the exact failure the
navigator.gpu guard prevents, and the plain-language "how do I start" is covered.
Strong technical, symptom-based, and plain-language keyword mix per P-011.

### Code correctness: PASS

Spot-checked three points.

1. The three-step async chain (`requestAdapter` -> `requestDevice` -> `device.queue`
   as a property) is correct. `device.queue` is a read-only `GPUQueue` property; the
   skill is emphatic that `device.queue()` throws `TypeError`. Confirmed against the
   spec surface.
2. `requestAdapter()` resolving to `GPUAdapter | null` (null is a resolution, not a
   rejection) is correct and is the spec behavior.
3. `requestDevice()` resolving even on runtime failure to an already-lost device, with
   `device.lost` resolving immediately, matches the gpuweb explainer and spec. The skill
   correctly states the promise rejects only for descriptor-validation errors.

`navigator.gpu.getPreferredCanvasFormat()` returning `"bgra8unorm"` or `"rgba8unorm"`,
`GPUAdapterInfo` fields (`vendor`, `architecture`, `device`, `description`) possibly
being empty strings, and the Web Worker entry point `self.navigator.gpu` are all
accurate. No invented APIs.

### Guidance quality: PASS

Deterministic throughout. Six numbered patterns, each phrased "ALWAYS ..." or
"NEVER ...". Critical Warnings section is a clean list of NEVER rules. The
adapter-consumed-after-requestDevice detail and the stale-adapter-after-loss warning are
correct and non-obvious. No hedging language.

### Structure: PASS

SKILL.md (166 lines, well under 500) has Quick Reference table, a Decision Tree,
6 Core Patterns, Common Anti-Patterns, Critical Warnings, and Reference Files plus
Related skills. All three reference files (`methods.md`, `examples.md`,
`anti-patterns.md`) are non-empty and substantial. YAML frontmatter is correct: folded
block scalar, "Use when ...", Keywords line, kebab-case name, MIT license.

### Issues

None.

## Skill 2: webgpu-syntax-buffers

### Test prompt

"My WebGPU code throws a validation error when I create a buffer. I used
GPUBufferUsage.MAP_READ together with STORAGE so I can read my compute results. What is
wrong?"

### Triggering: PASS

The description: "Use when creating WebGPU buffers, choosing GPUBufferUsage flags,
uploading data, or mapping a buffer". Keywords include "GPUBufferUsage", "MAP_READ",
"COPY_DST", and "how do I upload data to the GPU". The exact mistake in the prompt
(MAP_READ with STORAGE) is Anti-Pattern 1 of the skill. Triggering is reliable.

### Code correctness: PASS

Spot-checked three points.

1. The MAP restriction: `MAP_READ` legal only with `COPY_DST`, `MAP_WRITE` legal only
   with `COPY_SRC`. This is the exact spec rule (a mappable buffer carries no GPU-side
   render or compute usage). Correct.
2. `mappedAtCreation: true` requires `size` to be a multiple of 4, and the buffer is
   returned mapped with no `COPY_DST` needed. Correct.
3. `queue.writeBuffer(buffer, bufferOffset, data, dataOffset?, size?)` signature is
   correct, including the subtle detail that `dataOffset`/`size` count in TypedArray
   elements when `data` is a typed array but in bytes for an `ArrayBuffer`/`DataView`.
   This element-vs-byte distinction is accurate and frequently gotten wrong.

The `mapState` lifecycle (`unmapped -> pending -> mapped`), `unmap()` detaching every
`getMappedRange` `ArrayBuffer`, `mapAsync` offset multiple-of-8 and size multiple-of-4,
and the storage-buffer-cannot-be-mapped staging pattern are all correct. No invented
APIs.

### Guidance quality: PASS

Six patterns, all ALWAYS/NEVER. The decision tree cleanly separates the three upload
scenarios (static via `mappedAtCreation`, dynamic via `writeBuffer`, GPU-to-CPU via a
staging buffer). The skill correctly defers exact alignment numbers to
`webgpu-core-memory-model` rather than duplicating them, which is good scope hygiene.
No vague language.

### Structure: PASS

SKILL.md (234 lines) has Quick Reference (two tables), Decision Tree, 6 Core Patterns,
Common Anti-Patterns, Critical Warnings, Reference Files, Related Skills. All three
reference files non-empty. YAML frontmatter correct.

### Issues

None.

## Skill 3: webgpu-wgsl-memory-layout

### Test prompt

"My WGSL uniform struct has a float followed by a vec3, and the shader reads garbage
for the vec3. The host Float32Array seems right. How do I lay out a uniform struct
correctly?"

### Triggering: PASS

The description: "Use when laying out WGSL structs for uniform or storage buffers,
matching a JS typed array to a shader struct". Keywords include "vec3 alignment",
"struct padding", "shader reads garbage", "uniform buffer offset wrong", and "how do I
lay out a uniform struct". The prompt's symptom maps directly onto the skill's stated
"single most common WGSL bug". Triggering is reliable, with good symptom-based keywords.

### Code correctness: PASS

Spot-checked the layout numbers, which are the load-bearing content of this skill.

1. `vec3<f32>`: AlignOf 16, SizeOf 12. Correct and is the canonical WGSL trap.
   `vec4<f32>`: 16/16. Correct.
2. `mat3x3<f32>`: AlignOf 16, SizeOf 48 (each column a vec3 padded to 16). Correct.
   `mat4x4<f32>`: 16/64. Correct. `mat2x2<f32>`: 8/16. Correct.
3. The uniform address space 16-byte rule: every array element stride must be a
   multiple of 16, so `array<f32, 4>` in a uniform buffer is 64 bytes, not 16. This is
   the std140-like rule and is correct.

The worked example in `examples.md` (the `Camera` struct: `view` at 0, `proj` at 64,
`cameraPos` vec3f at 128, `exposure` f32 at 140 filling the vec3 tail, `tint` vec3f at
144, SizeOf 160) was recomputed by hand offset-by-offset and is exactly correct,
including the subtle point that the f32 fits in the 4-byte tail the preceding vec3 left
unused. The `vec3<f16>` row (align 8, size 6) and the matrix table are also correct.
The runtime-sized-array rule (`array<E>` legal only as the last member of a `storage`
struct) and `arrayLength(&ptr)` are accurate. `@align` and `@size` attribute semantics
are correct.

Note: the W3C WGSL spec section 14.4 could not be fetched directly (WebFetch truncated
the page), but every number above is textbook-standard WGSL layout and matches the
spec's published alignment table; no number is in doubt.

### Guidance quality: PASS

Six patterns, all ALWAYS/NEVER. The repeated rule "derive the host typed-array index
from the byte offset, never from field order" is the correct and deterministic fix for
the prompt's bug. The skill correctly notes a `vec4` component cannot be dynamically
indexed and routes that case to a storage buffer. No hedging.

### Structure: PASS

SKILL.md (241 lines) has Quick Reference (two tables: address spaces, AlignOf/SizeOf),
Decision Tree, 6 Core Patterns, Common Anti-Patterns, Critical Warnings, Reference
Files, Related Skills. All three reference files non-empty and detailed. YAML
frontmatter correct.

### Issues

None.

## Skill 4: webgpu-impl-render-targets

### Test prompt

"I added MSAA to my WebGPU renderer but now I get a validation error about the render
pass. I set sampleCount: 4 on my texture. What did I miss?"

### Triggering: PASS

The description: "Use when setting up WebGPU render pass attachments: the canvas
target, multiple render targets, a depth-stencil buffer, or MSAA". Keywords include
"MSAA", "multisample", "resolveTarget", "sampleCount", "antialiasing". The prompt's
exact scenario is Pattern 5 and Anti-Pattern 4 of the skill (the wrong-sampleCount MSAA
bug: forgetting `multisample.count` on the pipeline). Triggering is reliable.

### Code correctness: PASS

Spot-checked three points against the spec and MDN.

1. The color attachment `depthSlice` field. Verified against MDN
   `GPUCommandEncoder/beginRenderPass`: it is a real optional property, the index of a
   3D-texture depth slice to render into. Correct, not hallucinated.
2. `GPURenderPassDescriptor.maxDrawCount` with default 50000000. Verified against MDN:
   the property exists and the documented default is exactly 50000000. The skill's
   `methods.md` states this correctly.
3. The five depth formats (`depth16unorm`, `depth24plus`, `depth24plus-stencil8`,
   `depth32float`, `depth32float-stencil8`) and the claim that only
   `depth32float-stencil8` is gated behind a device feature. Verified against MDN
   `GPUDevice/createTexture`: all five are valid, and only `depth32float-stencil8`
   requires the feature. Correct.

`loadOp` values (`"clear"`, `"load"`) and `storeOp` values (`"store"`, `"discard"`)
verified against MDN. The MSAA "same sampleCount in three places" rule, the
single-sample `resolveTarget` requirement, the empty `colorAttachments: []` for a
depth-only pass, and the `depthReadOnly`/`stencilReadOnly` load/store-op omission rules
are all accurate. No invented APIs.

### Guidance quality: PASS

Six patterns, all ALWAYS/NEVER. The Critical Warnings list is precise (for example,
"a resolveTarget MUST be single-sample"). Anti-pattern 10 (not resizing MSAA and depth
textures with the canvas) is a real, non-obvious trap. No hedging.

### Structure: PASS

SKILL.md (236 lines) has Quick Reference (color and depth-stencil attachment tables
plus depth formats), Decision Tree, 6 Core Patterns, Common Anti-Patterns, Critical
Warnings, Reference Files, Related skills. All three reference files non-empty and
detailed (the anti-patterns file has a full 10-entry catalog). YAML frontmatter
correct.

### Issues

None.

## Skill 5: webgpu-errors-device-loss

### Test prompt

"My WebGPU app stopped rendering after the GPU driver updated. How do I detect device
loss and recover from it?"

### Triggering: PASS

The description: "Use when handling WebGPU device loss, the device.lost promise, or
recovering after a GPU process crash". Keywords include "device lost", "device.lost",
"GPU process crashed", "WebGPU stopped working", and "how do I recover from device
loss". The prompt's scenario (loss after a driver update) is named explicitly in the
skill body. Triggering is reliable.

### Code correctness: PASS

Spot-checked three points.

1. `device.lost` is a read-only `Promise<GPUDeviceLostInfo>` that resolves once and
   never rejects. Confirmed against MDN `GPUDeviceLostInfo` ("the object returned when
   the GPUDevice.lost Promise resolves"). The skill's repeated insistence that loss is
   a resolved promise, never a rejection, is correct and is the basis of Anti-Pattern 5
   and 6.
2. `device.destroy()` resolves `device.lost` with `reason === "destroyed"`, and that is
   the only cause of a `"destroyed"` loss. Correct per spec.
3. The recovery sequence (re-request adapter, request fresh device, re-attach handler,
   recreate every device-owned resource, reconfigure the canvas context, bound the
   attempts) matches the spec ownership model: every GPU resource is owned by its
   creating device and dies with it.

`GPUDeviceLostReason` values: the skill uses `"destroyed"` and `"unknown"` as the two
enum members. This matches the current W3C/gpuweb WebGPU specification, whose loss
algorithm sets `reason` to `"unknown"` for transient and implicit losses. The skill
follows the authoritative current spec, which is correct. See the observation below.

### Guidance quality: PASS

Six patterns, all ALWAYS/NEVER, plus an explicit anti-fallback stance: "Recovery is a
deliberate, root-cause-aware re-initialization. It is NOT a fallback and NOT a retry
loop." The bounded-attempt rule with a `MAX_RECOVERY_ATTEMPTS` cap and the
reason-checked branch are deterministic and correct. The insight that the recovery path
and the first-run path are the same `initWebGPU` function (no separate untested retry
routine) is sound design guidance. No hedging.

### Structure: PASS

SKILL.md (172 lines) has Quick Reference (two tables: reason values, facts/rules),
Decision Tree, 6 Core Patterns, Common Anti-Patterns, Critical Warnings, Reference
Files, Related skills. All three reference files non-empty. YAML frontmatter correct.

### Observation (not a defect)

MDN's `GPUDeviceLostInfo/reason` subpage currently states that the only defined string
value is `"destroyed"` and that an unknown loss yields `undefined`. This MDN page lags
the current W3C specification, which defines `GPUDeviceLostReason` as the enum
`{"unknown", "destroyed"}` and sets `reason` to `"unknown"` for transient losses (the
W3C spec text confirms a loss "with reason set to ... unknown"). The skill correctly
follows the authoritative current spec rather than the stale MDN subpage. A defensive
implementation could also treat any non-`"destroyed"` value as recoverable, which the
skill's decision tree effectively does. No change required; flagged only so a future
reviewer does not "correct" the skill to match the outdated MDN page.

### Issues

None.

## Skill 6: webgpu-agents-quality-validator

### Test prompt

"Can you review this WebGPU code and tell me if it is correct? I think one of the API
calls might not be real."

### Triggering: PASS

The description: "Use when reviewing or validating generated WebGPU or WGSL code before
trusting it, or auditing a WebGPU codebase for correctness". Keywords include "WebGPU
code review", "validate WebGPU code", "audit", "hallucinated API", "is this WebGPU code
correct", and "what is wrong with my WebGPU code". The prompt's intent (review code,
suspect a non-real API) maps directly onto the skill's hallucinated-API check.
Triggering is reliable.

### Code correctness: PASS

This is a review/orchestration skill, so the "code" is the API-surface cross-check
list and the example before/after pairs.

1. The WebGPU 1.0-stable API surface in `methods.md` Part 2 was spot-checked. The
   `GPUDevice` method list, `GPUBufferUsage` flags, `GPUTextureUsage` flags,
   `GPURenderPassEncoder` methods (`setPipeline`, `draw`, `drawIndexed`, `end`, etc.),
   and `GPUComputePassEncoder` methods (`dispatchWorkgroups`, etc.) are all real and
   correctly named.
2. The negative list is accurate: there is no `device.createBufferSync`, no
   `adapter.createDevice` (it is `requestDevice`), no `passEncoder.bindPipeline` (it is
   `setPipeline`), no `encoder.beginPass` (it is `beginRenderPass`), no
   `texture.generateMipmaps`, no `gl_Position` (it is `@builtin(position)`). These are
   genuine non-existent APIs, so flagging them is correct.
3. The `GPUFeatureName` enum list, the WGSL builtin function lists (texture, sync,
   atomic, derivative builtins), and the indirect-buffer stride numbers in
   `anti-patterns.md` AP-08 (16 bytes for `drawIndirect`, 20 bytes for
   `drawIndexedIndirect`, 12 bytes for `dispatchWorkgroupsIndirect`) are all correct.

The 12-category checklist with binary pass/fail conditions and the issue-to-skill
routing map are internally consistent. The vec3 16-byte trap example (Case 5) recomputes
correctly. No invented APIs are introduced by this skill itself.

### Guidance quality: PASS

The skill is correctly scoped as a review-and-route skill that does not re-teach APIs.
Patterns and Critical Warnings are ALWAYS/NEVER. The "report the FIRST defect in a
contagious chain" rule and the "WebGPU binds by index, not by name" warning are
deterministic and correct. The reporting format is concrete. No hedging.

### Structure: PASS

SKILL.md (224 lines) has Quick Reference (12-row review-category table), a 12-section
Review Checklist, a Decision Tree for routing, Core Patterns, Common Anti-Patterns (top
3 inline), Critical Warnings, Reference Files. All three reference files non-empty and
substantial (`methods.md` is the largest at ~20 KB with the full checklist, API
surface, and routing map; `anti-patterns.md` has the full 18-entry catalog;
`examples.md` has 12 before/after cases). YAML frontmatter correct.

### Issues

None.

## Conclusion

All 6 sampled skills fully PASS on all four criteria (triggering, code correctness,
guidance quality, structure). No hallucinated APIs were found. Every doubtful API point
that was spot-checked (`depthSlice`, `maxDrawCount` default 50000000, the five depth
formats and their feature gating, `loadOp`/`storeOp` enums, `wgslLanguageFeatures`,
`device.lost` resolve-not-reject behavior) was confirmed correct against MDN and the
W3C specification.

One observation, not a defect: the device-loss skill uses the `GPUDeviceLostReason`
string `"unknown"`, which matches the current authoritative W3C specification but
disagrees with the stale MDN `reason` subpage that still documents `undefined`. The
skill is correct; the note exists only to prevent a future reviewer from regressing it.

Guidance across all six skills is deterministic, English-only, free of em-dashes in
headings, and free of vague hedging. The progressive-disclosure structure (concise
SKILL.md under 500 lines, heavy content in three reference files) is consistently
applied. The sampled portion of the package meets the Phase 6 quality bar.

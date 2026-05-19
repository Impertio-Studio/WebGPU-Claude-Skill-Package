# WebGPU Skill Package : Definitive Masterplan

## Status

Phase 3 complete. Finalized from the raw masterplan after vooronderzoek review.
Date : 2026-05-20

- Technology : WebGPU (native browser API) + WGSL (shader language)
- Versions : WebGPU 1.0-stable. Chrome 113+, Safari 26+, Firefox 141+
- Prefix : webgpu
- Categories : core, syntax, wgsl, impl, errors, agents (six : standard 5 + wgsl, per D-009)
- License : MIT
- Positioning : framework-agnostic, native API + WGSL only (D-008). No Three.js/TSL/Babylon.

---

## Decisions Made During Refinement

| ID | Decision | Rationale | Source |
|----|----------|-----------|--------|
| R-01 | **ADD** category `webgpu-wgsl/` (6th category) | WebGPU splits cleanly into host-side JS API and device-side shader language. WGSL is a full language: own category, not diluted into syntax. | DECISIONS.md D-009 |
| R-02 | **ADD** `webgpu-core-workers` | WebGPU in Web Workers / OffscreenCanvas has distinct setup (`WorkerNavigator.gpu`, `transferControlToOffscreen`) and is a real pain point not covered by `core-architecture`. | Vooronderzoek sub-topic #4 |
| R-03 | **MERGE** samplers + external-texture into `webgpu-syntax-textures` | Samplers and external textures are tightly coupled to texture binding; one canonical texture-resource skill (references/ absorbs the volume). | Sub-topics #1, #3 |
| R-04 | **MERGE** query-sets into `webgpu-syntax-command-encoder` | `resolveQuerySet` is an encoder method and `timestampWrites` a pass option; queries belong with command recording. | Sub-topic #2 |
| R-05 | **RENAME + EXPAND** raw `wgsl-address-spaces` to `webgpu-wgsl-memory-layout` | Address spaces and layout/alignment rules are one inseparable topic; the std140-like uniform rule and the vec3 16-byte trap are the single largest WGSL bug source. | Sub-topic #6 |
| R-06 | **ADD** `webgpu-wgsl-textures` | WGSL texture/sampler handle types and the `textureSample` family with per-stage legality are substantial and were spread thin across `wgsl-builtins`. | Sub-topic #9 |
| R-07 | **ADD** `webgpu-wgsl-uniformity` | Uniform control flow and `derivative_uniformity` diagnostics are a frequent real-world error source; merges `enable`/`requires`/`diagnostic` directive coverage (sub-topic #10). | Sub-topics #7, #10 |
| R-08 | **MERGE** const/override constants into `webgpu-wgsl-syntax` | `const` and `override` are declaration forms; they belong with the language-syntax skill. | Sub-topic #8 |
| R-09 | **MERGE** subgroups into `webgpu-wgsl-compute-shaders` | Subgroup builtins are compute-stage SIMD primitives and experimental/Chrome-mostly; a section, not a skill. | Sub-topic #13 |
| R-10 | **MERGE** compatibility-mode into `webgpu-core-limits-features` | `featureLevel: "compatibility"` is a limits/feature tier; it belongs with feature negotiation. | Sub-topic #14 |
| R-11 | **ADD** `webgpu-impl-buffer-upload`, merging readback + upload-strategies | `writeBuffer` vs `mappedAtCreation` vs staging-ring vs GPU→CPU readback (with the 256-byte `bytesPerRow` trap) is one decision-tree workflow. | Sub-topics #5, #16 |
| R-12 | **MERGE** render-bundles + timestamp-profiling into `webgpu-impl-performance` | Render bundles and on-GPU timestamp profiling are both performance levers; one performance skill with deep references/. | Sub-topics #11, #17 |
| R-13 | **MERGE** gpu-driven-rendering into `webgpu-impl-instancing-indirect` | GPU-driven rendering is compute culling plus indirect draws; the indirect mechanics already live here. | Sub-topic #12 |
| R-14 | **MERGE** mipmap-generation into `webgpu-impl-webgl-migration` | WebGPU has no automatic mipmap generation; manual generation is the canonical WebGL-port gap and belongs with migration. | Sub-topic #15 |
| R-15 | **CORRECT** version baseline : Safari 18 to Safari 26+ | Research verified WebGPU shipped in the Safari 26 / iOS 26 family (mid-2025), not Safari 18. CLAUDE.md / REQUIREMENTS.md inherited the wrong inferred label. | Vooronderzoek version baseline |

**Result** : 31 raw skills + 17 research sub-topics (48 candidates) → **35 definitive skills**.
4 new standalone skills added (`core-workers`, `wgsl-memory-layout` as rename+expand,
`wgsl-textures`, `wgsl-uniformity`, `impl-buffer-upload`), 13 sub-topics merged into
existing skills, 0 drops. Every research finding has a home.

---

## Definitive Skill Inventory (35 skills)

Complexity : S = small, M = medium, L = large (drives reference-file depth, not SKILL.md
line budget — every SKILL.md stays under 500 lines per D-003).

### webgpu-core/ (6 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-core-architecture` | navigator.gpu entry point; adapter/device/queue chain and ownership model; why adapter and device are separate; 4-phase runtime model (init, record, submit, async exec); secure-context requirement | `navigator.gpu`, `GPU`, `requestAdapter`, `GPUAdapter`, `requestDevice`, `GPUDevice`, `GPUQueue`, `GPUAdapterInfo` | PART A §1 | M | none |
| `webgpu-core-limits-features` | adapter vs device limits; `requiredLimits`/`requiredFeatures`; the negotiation algorithm; full `GPUFeatureName` enum with version gates; `featureLevel: "compatibility"` tier | `GPUSupportedLimits`, `GPUSupportedFeatures`, `requiredLimits`, `requiredFeatures`, `GPUFeatureName`, `featureLevel` | PART A §2, PART C §12 | M | architecture |
| `webgpu-core-pipeline-architecture` | render vs compute pipeline conceptual model; `GPUShaderModule`; pipeline layout (`"auto"` vs explicit `GPUPipelineLayout`); async pipeline creation; pipeline reuse and caching | `createShaderModule`, `GPURenderPipeline`, `GPUComputePipeline`, `GPUPipelineLayout`, `createPipelineLayout`, `createRenderPipelineAsync` | PART A §3 | M | architecture |
| `webgpu-core-memory-model` | host-side alignment rules : buffer size mult-4, `writeBuffer` mult-4, `mapAsync`/`getMappedRange` offset mult-8, dynamic offset 256, `bytesPerRow` 256; texel-block origin alignment | `minUniformBufferOffsetAlignment`, `minStorageBufferOffsetAlignment`, `bytesPerRow`, alignment limits | PART A §9 | M | architecture |
| `webgpu-core-cross-browser` | Chrome (Dawn) / Safari (WebKit) / Firefox (wgpu) differences; feature-detection patterns; version gating; `wgslLanguageFeatures`; `getPreferredCanvasFormat` portability | `adapter.features.has()`, `device.features.has()`, `navigator.gpu.wgslLanguageFeatures`, `getPreferredCanvasFormat` | PART C §12 | M | limits-features |
| `webgpu-core-workers` | WebGPU in Web Workers; `WorkerNavigator.gpu`; OffscreenCanvas + `transferControlToOffscreen`; which contexts are unsupported; render-on-worker pattern | `WorkerNavigator.gpu`, `OffscreenCanvas`, `transferControlToOffscreen`, `getContext("webgpu")` in worker | PART A §1 | S | architecture |

### webgpu-syntax/ (7 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-syntax-buffers` | `createBuffer`; full `GPUBufferUsage` flag set; `MAP_READ`+`COPY_DST` / `MAP_WRITE`+`COPY_SRC` restriction; `mappedAtCreation`; `mapAsync`/`getMappedRange`/`unmap`; `mapState` lifecycle; `writeBuffer` | `createBuffer`, `GPUBufferUsage`, `GPUBuffer`, `mapAsync`, `getMappedRange`, `unmap`, `GPUMapMode`, `queue.writeBuffer` | PART A §4, PART C §4 | M | architecture, core-memory-model |
| `webgpu-syntax-textures` | `createTexture`; `GPUTextureFormat` / `GPUTextureUsage`; `createView`, view dimensions, mip levels, multisample; `createSampler` (address modes, filters, comparison samplers); `importExternalTexture` and `GPUExternalTexture` per-frame lifetime | `createTexture`, `GPUTexture`, `createView`, `GPUTextureView`, `createSampler`, `GPUSampler`, `importExternalTexture` | PART A §5 | L | architecture |
| `webgpu-syntax-bind-groups` | `createBindGroupLayout` / `createBindGroup`; the five entry layout types; `GPUShaderStage` visibility; dynamic offsets; `getBindGroupLayout` from auto layout; auto-vs-explicit non-interchangeability | `createBindGroupLayout`, `createBindGroup`, `GPUBindGroupLayoutEntry`, `GPUShaderStage`, `GPUBufferBinding`, dynamic offsets | PART A §6 | L | buffers, textures |
| `webgpu-syntax-command-encoder` | `createCommandEncoder`; `beginRenderPass`/`beginComputePass`; copy methods; `finish`; `queue.submit`; `onSubmittedWorkDone`; `GPUQuerySet` (occlusion + timestamp), `resolveQuerySet`, `timestampWrites`; debug groups | `createCommandEncoder`, `GPUCommandEncoder`, `beginRenderPass`, `copyBufferToBuffer`, `finish`, `queue.submit`, `createQuerySet`, `resolveQuerySet` | PART A §7, PART A §2, PART C §11 | L | architecture |
| `webgpu-syntax-render-pipeline` | `GPURenderPipelineDescriptor`; vertex state + `GPUVertexBufferLayout`; fragment state + targets + blend; primitive state; depth-stencil state; multisample state | `createRenderPipeline`, `GPURenderPipelineDescriptor`, `GPUVertexBufferLayout`, `GPUBlendState`, `GPUDepthStencilState` | PART A §3 | L | pipeline-architecture, bind-groups |
| `webgpu-syntax-compute-pipeline` | `GPUComputePipelineDescriptor`; compute pass; `dispatchWorkgroups`; `dispatchWorkgroupsIndirect`; workgroup-count math; `@workgroup_size` coupling | `createComputePipeline`, `GPUComputePipelineDescriptor`, `GPUComputePassEncoder`, `dispatchWorkgroups`, `dispatchWorkgroupsIndirect` | PART A §3, PART C §3 | M | pipeline-architecture, bind-groups |
| `webgpu-syntax-canvas-context` | `getContext("webgpu")`; `GPUCanvasConfiguration`; `configure`; `getCurrentTexture` per-frame rule; `alphaMode`; `getPreferredCanvasFormat`; `ResizeObserver` resize pattern | `getContext("webgpu")`, `GPUCanvasContext`, `configure`, `getCurrentTexture`, `getPreferredCanvasFormat` | PART A §8 | M | architecture |

### webgpu-wgsl/ (8 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-wgsl-syntax` | scalar/vector/matrix/array/struct types; predeclared aliases; abstract numerics + materialization; `var`/`let`/`const`/`override` + `@id`; operators; swizzling; control flow; functions (no recursion) | `vecN<T>`, `matCxR<T>`, `array<T,N>`, `struct`, `alias`, `var`, `let`, `const`, `override`, `fn` | PART B §1, §2, §3, §4 | M | none |
| `webgpu-wgsl-memory-layout` | the 6 address spaces; pointers + access modes; `AlignOf`/`SizeOf`; vec3 16-byte trap; uniform std140-like 16-byte array stride; `@align`/`@size`; runtime-sized arrays + `arrayLength`; host/shader offset matching | `function`/`private`/`workgroup`/`uniform`/`storage`/`handle`, `ptr<>`, `@align`, `@size`, `arrayLength` | PART B §8, PART A §9 | L | wgsl-syntax |
| `webgpu-wgsl-builtins` | builtin functions (math, trig, geometric, integer/bit, pack/unpack, derivatives); builtin values per stage with the full direction/type table | `dot`, `cross`, `normalize`, `mix`, `clamp`, `pack4x8unorm`, `dpdx`, `@builtin(...)` values | PART B §6, §7 | M | wgsl-syntax |
| `webgpu-wgsl-textures` | WGSL texture handle types (`texture_2d`, `texture_depth_2d`, `texture_storage_2d`, `texture_cube`, multisampled, `texture_external`); `sampler`/`sampler_comparison`; `textureSample` family; `textureLoad`/`Store`/`Gather`; per-stage legality | `texture_2d<T>`, `texture_storage_2d<F,A>`, `sampler`, `textureSample`, `textureSampleLevel`, `textureLoad`, `textureStore` | PART B §7 | M | wgsl-syntax |
| `webgpu-wgsl-vertex-shaders` | `@vertex` entry point; vertex attributes via `@location`; `@builtin(vertex_index/instance_index/position)`; inter-stage varyings; `@interpolate`; `@invariant`; clip space | `@vertex`, `@location`, `@builtin(position)`, `@interpolate`, `@invariant` | PART B §5, §9 | M | wgsl-syntax |
| `webgpu-wgsl-fragment-shaders` | `@fragment` entry point; `@builtin(position/front_facing/frag_depth/sample_index/sample_mask)`; MRT `@location` outputs; sample-rate shading; `discard`; depth output and early-Z | `@fragment`, `@builtin(frag_depth)`, `@builtin(front_facing)`, `discard`, MRT outputs | PART B §9 | M | wgsl-vertex-shaders |
| `webgpu-wgsl-compute-shaders` | `@compute` + mandatory `@workgroup_size`; `workgroup_id`/`local`/`global_invocation_id`; `var<workgroup>`; `atomic<T>` + atomic builtins; `workgroupBarrier`/`storageBarrier`; subgroup builtins | `@compute`, `@workgroup_size`, `global_invocation_id`, `var<workgroup>`, `atomicAdd`, `workgroupBarrier`, `subgroupAdd` | PART B §9, PART C §6 | M | wgsl-memory-layout |
| `webgpu-wgsl-uniformity` | uniform control flow; why `textureSample`/`dpdx`/barriers require uniformity; `derivative_uniformity` diagnostics; `@diagnostic`; `enable`/`requires`/`diagnostic` directives; feature gating (`f16`, `subgroups`, `clip-distances`) | uniform control flow, `@diagnostic`, `enable f16`, `requires`, `workgroupUniformLoad` | PART B §7, §9, PART A §2 | M | wgsl-syntax |

### webgpu-impl/ (9 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-impl-render-targets` | canvas color attachment; MRT; depth-stencil attachment + depth formats; MSAA (`sampleCount`, `resolveTarget`); `loadOp`/`storeOp`/`clearValue` | `GPURenderPassDescriptor`, `colorAttachments`, `depthStencilAttachment`, `resolveTarget`, `loadOp`, `storeOp` | PART C §1 | M | command-encoder, render-pipeline |
| `webgpu-impl-multipass` | multi-pass rendering; post-processing chains; full-screen passes; deferred shading / G-buffer; shadow mapping; ping-pong; the same-pass read-write hazard rule | render passes, intermediate textures, `RENDER_ATTACHMENT`+`TEXTURE_BINDING`, comparison samplers | PART C §2 | L | render-targets |
| `webgpu-impl-instancing-indirect` | instanced draws; `drawIndirect`/`drawIndexedIndirect` exact buffer layouts; `dispatchWorkgroupsIndirect`; `indirect-first-instance`; GPU-driven rendering (compute culling + indirect); `multiDrawIndirect` | `draw`, `drawIndexedIndirect`, `dispatchWorkgroupsIndirect`, `GPUBufferUsage.INDIRECT`, `multiDrawIndirect` | PART C §3 | M | render-pipeline, compute-pipeline |
| `webgpu-impl-buffer-upload` | upload decision tree : `writeBuffer` vs `mappedAtCreation` vs staging-buffer ring; GPU→CPU readback via `MAP_READ` staging buffer; the 256-byte `bytesPerRow` padding and stripping | `writeBuffer`, `mappedAtCreation`, `mapAsync`, `copyBufferToBuffer`, `copyTextureToBuffer`, `bytesPerRow` | PART A §4, PART C §4, §5 | M | buffers, core-memory-model |
| `webgpu-impl-async-patterns` | `mapAsync` map-state lifecycle; `onSubmittedWorkDone`; `createRenderPipelineAsync`; `requestAnimationFrame` frame loop; avoiding CPU-GPU stalls | `mapAsync`, `mapState`, `onSubmittedWorkDone`, `createRenderPipelineAsync`, `requestAnimationFrame` | PART C §4 | M | buffers |
| `webgpu-impl-performance` | workgroup-size tuning; pipeline and bind-group caching; render bundles (`GPURenderBundleEncoder`); command-buffer reuse; state-change minimization; buffer sub-allocation; timestamp-query profiling | `createRenderBundleEncoder`, `GPURenderBundle`, `executeBundles`, dynamic offsets, `timestamp-query` | PART C §5, PART A §2 | L | command-encoder |
| `webgpu-impl-compute-usecases` | image processing; particle systems; physics simulation; reduction / prefix-sum / scan; workgroup-shared-memory tiling | compute pipeline, storage buffers, storage textures, `var<workgroup>`, `dispatchWorkgroupsIndirect` | PART C §6 | M | compute-pipeline, wgsl-compute-shaders |
| `webgpu-impl-render-usecases` | PBR material setup; full-screen quad (oversized-triangle trick); screen-space effects (SSAO, SSR); post-processing | render pipeline, bind groups, full-screen pass, `texture_depth_2d` | PART C §7 | M | render-pipeline, multipass |
| `webgpu-impl-webgl-migration` | WebGL to WebGPU concept mapping; clip-space Z `[0,1]`; no global state; bind groups vs uniforms; render passes vs FBOs; manual mipmap generation; port pitfalls | command encoder vs immediate mode, WGSL vs GLSL, manual mipmap chain | PART C §8 | M | architecture, render-pipeline |

### webgpu-errors/ (3 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-errors-device-loss` | `device.lost` promise; `GPUDeviceLostInfo` `reason` (`"destroyed"` vs `"unknown"`); explicit recovery pattern : re-request adapter + device, recreate ALL resources; NO silent retry loop | `device.lost`, `GPUDeviceLostInfo`, `device.destroy()`, recovery pattern | PART C §9 | M | architecture |
| `webgpu-errors-validation` | `GPUValidationError` / `GPUOutOfMemoryError` / `GPUInternalError`; `pushErrorScope`/`popErrorScope` LIFO stack; `uncapturederror` event; contagious-error model; common validation failures | `pushErrorScope`, `popErrorScope`, `GPUError`, `uncapturederror`, `GPUValidationError` | PART C §10 | M | architecture |
| `webgpu-errors-debugging` | object `label` discipline; error scopes for isolation; `getCompilationInfo` / `GPUCompilationMessage`; debug groups and markers; `chrome://gpu`; RenderDoc / PIX captures | `label`, `getCompilationInfo`, `GPUCompilationMessage`, `pushDebugGroup`, `insertDebugMarker` | PART C §11 | M | errors-validation |

### webgpu-agents/ (2 skills)

| Name | Scope | Key APIs | Research | Cx | Deps |
|------|-------|----------|----------|----|----|
| `webgpu-agents-pipeline-orchestrator` | orchestrates correct adapter to device to pipeline to resource setup; chooses buffer usage flags; validates bind-group-layout / shader / pipeline consistency; routes to the right syntax/wgsl skills | references all core/syntax/wgsl skills | all | L | ALL |
| `webgpu-agents-quality-validator` | reviews generated WebGPU + WGSL code; catches hallucinated APIs, alignment errors, the 18-entry anti-pattern catalog, missing device-loss handling, unlabeled descriptors | references all skills + anti-pattern catalog | all + PART C catalog | L | ALL |

---

## Batch Execution Plan (DEFINITIVE)

Dependency chain : `core → syntax → wgsl → impl → errors → agents`. Batch size 3
(tmux-orchestration default). File-scope is isolated per skill directory : no two
skills share a file, so a worker never collides with another worker.

| Batch | Skills | Count | Depends on | Notes |
|-------|--------|-------|-----------|-------|
| 1 | `core-architecture`, `core-limits-features`, `core-pipeline-architecture` | 3 | none | Foundation : entry point, capabilities, pipeline model |
| 2 | `core-memory-model`, `core-cross-browser`, `core-workers` | 3 | B1 | Cross-cutting core concerns |
| 3 | `syntax-buffers`, `syntax-textures`, `syntax-command-encoder` | 3 | B1-2 | Primary GPU resources + command recording |
| 4 | `syntax-bind-groups`, `syntax-render-pipeline`, `syntax-compute-pipeline` | 3 | B1-3 | Pipelines + resource binding |
| 5 | `syntax-canvas-context`, `wgsl-syntax`, `wgsl-memory-layout` | 3 | B1-4 | Canvas + WGSL language foundation |
| 6 | `wgsl-builtins`, `wgsl-textures`, `wgsl-uniformity` | 3 | B5 | WGSL builtins, texture handles, uniformity |
| 7 | `wgsl-vertex-shaders`, `wgsl-fragment-shaders`, `wgsl-compute-shaders` | 3 | B5-6 | The three shader stages |
| 8 | `impl-render-targets`, `impl-multipass`, `impl-instancing-indirect` | 3 | B3-7 | Render workflows |
| 9 | `impl-buffer-upload`, `impl-async-patterns`, `impl-performance` | 3 | B3-7 | Data movement + performance |
| 10 | `impl-compute-usecases`, `impl-render-usecases`, `impl-webgl-migration` | 3 | B3-9 | Use-case + migration workflows |
| 11 | `errors-device-loss`, `errors-validation`, `errors-debugging` | 3 | B1-4 | Error handling, validation, debugging |
| 12 | `agents-pipeline-orchestrator`, `agents-quality-validator` | 2 | ALL | Agent skills reference every other skill |

**Total** : 35 skills across 12 batches.

---

## Per-Skill Agent Prompts

### Constants (apply to every prompt)

```
WORKSPACE      = /home/freek/GitHub/WebGPU-Claude-Skill-Package
RESEARCH_FILE  = /home/freek/GitHub/WebGPU-Claude-Skill-Package/docs/research/vooronderzoek-webgpu.md
REQUIREMENTS   = /home/freek/GitHub/WebGPU-Claude-Skill-Package/REQUIREMENTS.md
SOURCES        = /home/freek/GitHub/WebGPU-Claude-Skill-Package/SOURCES.md
SKILL_DIR      = $WORKSPACE/skills/source/webgpu-<category>/webgpu-<category>-<topic>/
```

### Shared Quality Rules (every skill MUST satisfy)

1. `SKILL.md` under 500 lines (D-003). Overflow goes to `references/`.
2. Three reference files per skill : `references/methods.md`, `references/examples.md`,
   `references/anti-patterns.md`. All three are mandatory.
3. English only (D-001). Deterministic language : `ALWAYS X` / `NEVER Y`. Banned :
   "you might", "consider", "you could", "it is recommended".
4. NO em-dashes in section headings : use a colon. (Em-dashes anywhere in user-facing
   text are banned per the global typografie rule.)
5. NEVER a `README.md` inside a skill folder (L-010).
6. Every code example verified via WebFetch against a SOURCES.md approved URL. No
   hallucinated APIs, descriptor fields, enum values, or WGSL builtins.
7. Version annotations : note WebGPU 1.0-stable baseline and gate feature-dependent APIs
   (`shader-f16`, `timestamp-query`, `subgroups`, etc.) explicitly.
8. Each SKILL.md ends with a `Critical Warnings` section listing the NEVER rules.
9. `git commit` per skill : `feat(skill): webgpu-<category>-<topic>`.

### YAML Frontmatter (REQUIRED format : folded scalar, never quoted)

```yaml
---
name: webgpu-<category>-<topic>
description: >
  Use when <specific trigger scenario>.
  Prevents <the common mistake / anti-pattern>.
  Covers <key topics, API areas, version differences>.
  Keywords: <technical terms>, <symptom-based phrases like "black canvas",
  "nothing renders", "shader compile error">, <plain-language like "how do I",
  "getting started">.
license: MIT
compatibility: "Designed for Claude Code. Requires WebGPU 1.0-stable."
metadata:
  author: OpenAEC-Foundation
  version: "1.0"
---
```

Rules : description uses the folded block scalar `>` (NEVER a quoted string, L-006).
First words are `Use when`. A `Keywords:` line is mandatory and MUST mix technical
terms, symptom-based phrases, and plain-language synonyms (P-011).

### SKILL.md Structure (every skill)

```
# <skill title>
<1-2 line purpose>
## Quick Reference        : table of the key APIs / WGSL constructs
## Decision Tree(s)       : when to use which approach
## Core Patterns          : 3-6 deterministic ALWAYS/NEVER patterns with minimal code
## Common Anti-Patterns   : pointer into references/anti-patterns.md, top 3 inline
## Critical Warnings      : NEVER rules
## Reference Files        : links to references/methods.md, examples.md, anti-patterns.md
```

---

### Batch 1

#### Prompt : webgpu-core-architecture

```
## Task : Create the webgpu-core-architecture skill

Output dir : $WORKSPACE/skills/source/webgpu-core/webgpu-core-architecture/
Files      : SKILL.md (<500 lines), references/methods.md, references/examples.md,
             references/anti-patterns.md

Frontmatter name : webgpu-core-architecture
Description trigger : "Use when initializing WebGPU, setting up navigator.gpu, or
reasoning about the adapter/device/queue model." Keywords MUST include symptom phrases
like "navigator.gpu is undefined", "requestAdapter returns null", "WebGPU not available".

Scope (EXACT, do not exceed):
  - navigator.gpu entry point; secure-context (HTTPS/localhost) requirement
  - The three-step async chain: requestAdapter -> requestDevice -> device.queue
  - GPURequestAdapterOptions (powerPreference, forceFallbackAdapter)
  - Why adapter (physical) and device (logical) are separate; device as root owner
  - GPUAdapterInfo; the 4-phase runtime model (init, record, submit, async exec)
  - device.queue is a property, never a call

Research : Vooronderzoek PART A section 1 (Architecture / Runtime Model).
Anti-patterns to cover : not null-checking adapter; calling device.queue(); assuming
requestDevice never yields an already-lost device.
Cross-link : webgpu-core-limits-features, webgpu-errors-device-loss.

Apply Shared Quality Rules + YAML format + SKILL.md Structure above.
Quality gate before done : validate-frontmatter.js, validate-language.js,
validate-line-count.js, validate-structure.js, validate-emdash.js all exit 0.
```

> **NOTE** : This is the worked example. The orchestrator composes each remaining
> per-skill agent prompt directly from that skill's row in the Definitive Skill Inventory
> (Scope, Key APIs, Research, Deps) plus the Shared Quality Rules, YAML Frontmatter, and
> SKILL.md Structure sections above. One agent per skill, dispatched in batches of 3 per
> the Batch Execution Plan. Phase 5 mode : in-process Agent batches (approved 2026-05-20).

---

## Reflection Checkpoint (P-006a)

1. **Research sufficiency** : vooronderzoek covers all 35 skills. Each skill maps to a
   numbered research section. No gaps. Phase 4 topic-research is OPTIONAL per skill
   (Docker L-001 skip-pattern) because the 9560-word vooronderzoek is dense and verified.
2. **Scope reassessment** : 15 refinement decisions, 35 skills. Count is high but WebGPU
   genuinely spans a full host API plus a full shading language. Defensible.
3. **Plan revision** : batch order respects the dependency chain. No changes needed.
4. **Quality reflection** : quality rules are explicit and machine-checkable (5 validators).
5. **New discoveries** : version baseline corrected (R-15). DECISIONS.md D-008/D-009 cover
   positioning and the wgsl category.

## Next : Phase 4 + 5

After the user checkpoint approves this masterplan, expand the remaining 34 per-skill
prompt blocks, then run Phase 4 (topic research, interleaved) + Phase 5 (skill creation)
via the tmux-orchestration skill with 3 `skill-builder` workers, batches 1 to 12.

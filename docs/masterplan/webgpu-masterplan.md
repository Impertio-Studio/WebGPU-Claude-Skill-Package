# Masterplan : WebGPU

> Status : Phase 1 raw : pre-research
> Generated : 2026-05-19
> Raw inventory filled : 2026-05-20

## Scope

- Technology : WebGPU (native browser API) + WGSL (shader language)
- Versions : WebGPU 1.0-stable spec. Chrome 113+, Safari 18+, Firefox 141+
- Languages : JavaScript, TypeScript, WGSL
- Prefix : webgpu
- License : MIT

## Positioning

Framework-agnostic. This package covers the **native WebGPU API + WGSL native** only.
It deliberately does NOT cover Three.js + TSL (`dgreenheck/webgpu-claude-skill` covers
that), Babylon.js, or `@react-three/fiber`. The differentiator is pure spec-level API
and shader-language coverage. See DECISIONS.md D-008.

## Category Model

Standard 5 categories + 1 extra `wgsl/` category for shader-language depth (WebGPU
splits cleanly into host-side JS API and device-side WGSL):

| Category | Purpose |
|----------|---------|
| core/ | Architecture, runtime model, cross-cutting concerns |
| syntax/ | Host-side JS/TS API surface (objects, descriptors, methods) |
| wgsl/ | WGSL shader language + shader stages |
| impl/ | End-to-end rendering / compute workflows |
| errors/ | Error handling, validation, debugging, recovery |
| agents/ | Intelligent orchestration + quality validation |

## Identified Topics (raw, pre-research)

### Core

- `webgpu-core-architecture` : navigator.gpu, requestAdapter, requestDevice, GPUQueue, adapter/device/queue lifecycle and ownership model
- `webgpu-core-limits-features` : adapter limits, supported features, requiredLimits/requiredFeatures, timestamp-query, depth-clip-control, optional features negotiation
- `webgpu-core-pipeline-architecture` : render vs compute pipeline, GPUShaderModule, pipeline layout, explicit vs auto layout, pipeline caching
- `webgpu-core-memory-model` : buffer alignment rules, WGSL struct layout (std140-like), address spaces, host-shareable memory, byte-size/stride computation
- `webgpu-core-cross-browser` : Chrome vs Safari vs Firefox feature/limit/format differences, feature detection patterns, version gating

### Syntax

- `webgpu-syntax-buffers` : createBuffer, GPUBufferUsage flags, mapAsync, getMappedRange, unmap, mappedAtCreation, writeBuffer, staging buffers
- `webgpu-syntax-textures` : createTexture, GPUTextureFormat, GPUTextureUsage, createView, view dimensions, mip levels, array layers, multisample textures
- `webgpu-syntax-bind-groups` : GPUBindGroupLayout, GPUBindGroup, uniform/storage/sampler/texture entries, binding visibility, dynamic offsets
- `webgpu-syntax-command-encoder` : createCommandEncoder, beginRenderPass, beginComputePass, copyBufferToBuffer/Texture, finish, queue.submit
- `webgpu-syntax-render-pipeline` : GPURenderPipelineDescriptor, vertex state + buffers, fragment state + targets, primitive state, depth-stencil state, multisample state
- `webgpu-syntax-compute-pipeline` : GPUComputePipelineDescriptor, dispatchWorkgroups, dispatchWorkgroupsIndirect
- `webgpu-syntax-canvas-context` : getContext("webgpu"), configure, getCurrentTexture, alphaMode, present model, canvas resize handling

### WGSL

- `webgpu-wgsl-syntax` : scalar/vector/matrix types, operators, control flow, function declarations, var/let/const, type inference
- `webgpu-wgsl-builtins` : builtin functions (math, texture sampling, atomics, derivatives, pack/unpack), builtin values (@builtin)
- `webgpu-wgsl-address-spaces` : function/private/workgroup/uniform/storage/handle address spaces, access modes, memory model, ptr types
- `webgpu-wgsl-vertex-shaders` : @vertex entry point, vertex attributes (@location), @builtin(vertex_index/instance_index/position), inter-stage varyings
- `webgpu-wgsl-fragment-shaders` : @fragment entry point, @builtin(position/front_facing/frag_depth/sample_index/sample_mask), MRT outputs, sample-rate shading, discard
- `webgpu-wgsl-compute-shaders` : @compute, @workgroup_size, workgroup_id/local_invocation_id/global_invocation_id, var<workgroup>, atomics, workgroupBarrier/storageBarrier

### Implementation

- `webgpu-impl-render-targets` : canvas target, MRT, depth-stencil attachment, MSAA resolve, load/store ops, clear values
- `webgpu-impl-multipass` : multi-pass rendering, post-processing chains, deferred shading, shadow mapping, intermediate render targets
- `webgpu-impl-instancing-indirect` : instanced draw, drawIndirect, drawIndexedIndirect, dispatchWorkgroupsIndirect, indirect buffer layout
- `webgpu-impl-async-patterns` : mapAsync, onSubmittedWorkDone, createRenderPipelineAsync, error scope async flow, frame loop with requestAnimationFrame
- `webgpu-impl-performance` : workgroup-size tuning, bind-group/pipeline caching, command-buffer reuse, minimizing state changes, buffer sub-allocation
- `webgpu-impl-compute-usecases` : image processing, physics simulation, particle systems, prefix-sum/reduction patterns, ML inference building blocks
- `webgpu-impl-render-usecases` : PBR material setup, post-processing effects, screen-space techniques, full-screen quad pass
- `webgpu-impl-webgl-migration` : WebGL/WebGL2 to WebGPU migration mapping, conceptual differences, common port pitfalls

### Errors

- `webgpu-errors-device-loss` : device.lost promise, GPUDeviceLostInfo, recreate device, reupload resources, NO silent retry (explicit recovery pattern)
- `webgpu-errors-validation` : validation error categories, pushErrorScope/popErrorScope, uncapturederror event, common WGSL validation failures
- `webgpu-errors-debugging` : object labels, error scopes for debugging, Dawn debug markers, RenderDoc/PIX captures, WGSL compilation info messages

### Agents

- `webgpu-agents-pipeline-orchestrator` : orchestrates correct adapter→device→pipeline→resource setup, picks right buffer usage flags, validates bind-group layout consistency
- `webgpu-agents-quality-validator` : cross-skill consistency checks, validates generated WebGPU code against skill guidance, catches hallucinated APIs and alignment errors

## Estimated Skill Count

| Category | Estimated (raw) |
|----------|-----------------|
| core/ | 5 |
| syntax/ | 7 |
| wgsl/ | 6 |
| impl/ | 8 |
| errors/ | 3 |
| agents/ | 2 |
| **Total** | **~31** |

Final count is set in Phase 3 (Masterplan Refinement) after deep research, via the
Refinement Decisions table (MERGE / DROP / SPLIT / ADD).

## Next : Phase 2 Deep Research

After this raw masterplan is committed, dispatch research agents to produce
`docs/research/vooronderzoek-webgpu.md` (2000+ words, all sections per
BOOTSTRAP-RUNBOOK §4), verified via WebFetch against SOURCES.md approved URLs.

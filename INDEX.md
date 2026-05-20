# INDEX : WebGPU Skill Package Catalog

## Overview

35 deterministic Claude skills for WebGPU 1.0-stable (Chrome 113+, Safari 26+,
Firefox 141+) across 6 categories. Framework-agnostic: native WebGPU API and WGSL
only, no Three.js, TSL, or Babylon.js.

## Summary

| Category | Skills | Focus |
|----------|:------:|-------|
| **core** | 6 | Architecture, runtime model, cross-cutting concerns |
| **syntax** | 7 | Host-side JS/TS API objects and descriptors |
| **wgsl** | 8 | WGSL shader language and the three shader stages |
| **impl** | 9 | End-to-end rendering and compute workflows |
| **errors** | 3 | Error handling, validation, debugging, recovery |
| **agents** | 2 | Orchestration and code-quality validation |
| **Total** | **35** | |

## webgpu-core (6)

| Skill | Use when |
|-------|----------|
| `webgpu-core-architecture` | Initializing WebGPU, setting up navigator.gpu, or reasoning about the adapter/device/queue model and application lifecycle |
| `webgpu-core-limits-features` | Negotiating device limits and optional features, calling requestDevice with requiredLimits or requiredFeatures, or targeting the compatibility tier |
| `webgpu-core-pipeline-architecture` | Reasoning about render versus compute pipelines, shader modules, pipeline layouts, or choosing auto versus explicit pipeline layout |
| `webgpu-core-memory-model` | Computing buffer sizes, copy offsets, bytesPerRow for texture copies, or dynamic bind-group offsets |
| `webgpu-core-cross-browser` | Writing WebGPU code that must run across Chrome, Safari, and Firefox, or when a feature works in one browser but not another |
| `webgpu-core-workers` | Running WebGPU inside a Web Worker or rendering to an OffscreenCanvas off the main thread |

## webgpu-syntax (7)

| Skill | Use when |
|-------|----------|
| `webgpu-syntax-buffers` | Creating buffers, choosing GPUBufferUsage flags, uploading data, or mapping a buffer for CPU access |
| `webgpu-syntax-textures` | Creating textures, texture views, or samplers, choosing a format, or importing a video frame as an external texture |
| `webgpu-syntax-bind-groups` | Creating bind group layouts and bind groups, wiring uniforms, storage buffers, textures, and samplers into shaders, or using dynamic offsets |
| `webgpu-syntax-command-encoder` | Recording commands, beginning render or compute passes, copying buffers and textures, submitting work, or using query sets |
| `webgpu-syntax-render-pipeline` | Creating a render pipeline, configuring vertex buffers, fragment targets, blending, primitive topology, or depth-stencil state |
| `webgpu-syntax-compute-pipeline` | Creating a compute pipeline, encoding a compute pass, or dispatching workgroups directly or indirectly |
| `webgpu-syntax-canvas-context` | Configuring a WebGPU canvas, presenting rendered frames, or handling canvas resize |

## webgpu-wgsl (8)

| Skill | Use when |
|-------|----------|
| `webgpu-wgsl-syntax` | Writing WGSL shader code: declaring types, variables, operators, control flow, and functions |
| `webgpu-wgsl-memory-layout` | Laying out WGSL structs for uniform or storage buffers, matching a JS typed array to a shader struct, or choosing an address space |
| `webgpu-wgsl-builtins` | Calling WGSL builtin functions (math, geometric, integer, pack) or declaring builtin input and output values |
| `webgpu-wgsl-textures` | Declaring WGSL texture and sampler variables or sampling, loading, and storing texels in a shader |
| `webgpu-wgsl-vertex-shaders` | Writing a WGSL vertex shader: vertex attributes, the clip-space position output, and inter-stage varyings |
| `webgpu-wgsl-fragment-shaders` | Writing a WGSL fragment shader: color outputs, multiple render targets, depth output, sample-rate shading, or discard |
| `webgpu-wgsl-compute-shaders` | Writing a WGSL compute shader: workgroup size, invocation ids, shared workgroup memory, atomics, and barriers |
| `webgpu-wgsl-uniformity` | A WGSL shader hits a uniformity diagnostic, or when enabling optional WGSL features with enable or requires directives |

## webgpu-impl (9)

| Skill | Use when |
|-------|----------|
| `webgpu-impl-render-targets` | Setting up render pass attachments: the canvas target, multiple render targets, a depth-stencil buffer, or MSAA |
| `webgpu-impl-multipass` | Building multi-pass rendering: post-processing chains, deferred shading, shadow mapping, or ping-pong buffers |
| `webgpu-impl-instancing-indirect` | Drawing many instances, issuing indirect draws or dispatches, or building GPU-driven rendering |
| `webgpu-impl-buffer-upload` | Uploading data to a buffer or texture, or reading GPU results back to the CPU |
| `webgpu-impl-async-patterns` | Structuring a frame loop, mapping buffers asynchronously, or loading pipelines without blocking |
| `webgpu-impl-performance` | Optimizing performance: reducing command-submission cost, caching pipelines, using render bundles, or profiling on the GPU |
| `webgpu-impl-compute-usecases` | Building compute workloads: image processing, particle systems, physics simulation, or reduction and prefix-sum |
| `webgpu-impl-render-usecases` | Building render workloads: PBR materials, full-screen passes, post-processing, or screen-space effects |
| `webgpu-impl-webgl-migration` | Porting a WebGL or WebGL2 application to WebGPU, or mapping a WebGL concept to its WebGPU equivalent |

## webgpu-errors (3)

| Skill | Use when |
|-------|----------|
| `webgpu-errors-device-loss` | Handling device loss, the device.lost promise, or recovering after a GPU process crash |
| `webgpu-errors-validation` | A WebGPU call fails validation, capturing errors with error scopes, or handling the uncapturederror event |
| `webgpu-errors-debugging` | Debugging WebGPU: diagnosing validation messages, surfacing WGSL compile errors, or capturing a GPU frame |

## webgpu-agents (2)

| Skill | Use when |
|-------|----------|
| `webgpu-agents-pipeline-orchestrator` | Building a WebGPU application end to end, or deciding which WebGPU skill applies to the current step |
| `webgpu-agents-quality-validator` | Reviewing or validating generated WebGPU or WGSL code, or auditing a WebGPU codebase for correctness |

## Dependency Order

Skills are designed to be loaded on demand. When several apply, the natural learning
and dependency order is:

```
core  ->  syntax  ->  wgsl  ->  impl  ->  errors  ->  agents
```

`webgpu-agents-pipeline-orchestrator` is the recommended entry point for building a
WebGPU application from scratch: it routes to every other skill.

## Discovery

- npm-agentskills manifest : [package.json](package.json) `agents.skills[]` (35 entries)
- OpenAI Codex : [agents/openai.yaml](agents/openai.yaml)
- GitHub topic : `agentskills`

All 35 skills live under `skills/source/webgpu-{category}/webgpu-{category}-{topic}/`,
each with a `SKILL.md` and `references/` containing `methods.md`, `examples.md`, and
`anti-patterns.md`.

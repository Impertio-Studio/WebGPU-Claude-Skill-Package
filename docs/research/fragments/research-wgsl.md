# Deep Research — WGSL Shader Language (device-side)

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

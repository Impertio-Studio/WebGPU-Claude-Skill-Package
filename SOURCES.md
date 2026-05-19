# Sources — WebGPU Skill Package

## Approved Sources

All skill content MUST be verified against these approved sources. No unverified blog posts or AI-generated content.

### Primary Sources

| Source | URL | Type | Last Verified |
|--------|-----|------|---------------|
| WebGPU Specification (W3C) | https://www.w3.org/TR/webgpu/ | Official Specification | 2026-05-20 |
| WebGPU Specification (editor's draft) | https://gpuweb.github.io/gpuweb/ | Official Specification | 2026-05-20 |
| WGSL Specification (W3C) | https://www.w3.org/TR/WGSL/ | Official Specification | 2026-05-20 |
| WGSL Specification (editor's draft) | https://gpuweb.github.io/gpuweb/wgsl/ | Official Specification | 2026-05-20 |
| MDN WebGPU API (incl. WGSL overview) | https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API | Official Documentation | 2026-05-20 |
| WebGPU Explainer | https://gpuweb.github.io/gpuweb/explainer/ | Official Design Doc | 2026-05-20 |
| Chrome WebGPU docs | https://developer.chrome.com/docs/web-platform/webgpu | Official Vendor Docs | 2026-05-20 |
| WebGPU Samples | https://webgpu.github.io/webgpu-samples/ | Official Examples | 2026-05-20 |
| gpuweb GitHub (issues / explainer) | https://github.com/gpuweb/gpuweb | Source Repository | 2026-05-20 |

> **Dead link removed**: `https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API/WGSL`
> returns HTTP 404 (no dedicated MDN WGSL page exists). Use the W3C WGSL spec and the MDN
> WebGPU API overview for WGSL coverage. Per-object MDN pages
> (`/GPUDevice/createBuffer`, `/GPUBuffer/mapAsync`, etc.) are valid and approved.

### Secondary Sources (use only when primary is insufficient)

| Source | URL | Type | Last Verified |
|--------|-----|------|---------------|
| Chrome WebGPU release blog posts | https://developer.chrome.com/blog/ (search "webgpu") | Vendor Release Notes | 2026-05-20 |
| WebKit / Safari WebGPU blog posts | https://webkit.org/blog/ (search "webgpu") | Vendor Release Notes | Not yet |
| Firefox WebGPU release notes | https://www.mozilla.org/en-US/firefox/releases/ | Vendor Release Notes | Not yet |
| caniuse WebGPU | https://caniuse.com/webgpu | Cross-Browser Support Data | 2026-05-20 |
| toji.dev WebGPU Best Practices | https://toji.dev/webgpu-best-practices/ | Maintainer-authored Best Practices (cross-check only) | 2026-05-20 |
| WebGPU Fundamentals | https://webgpufundamentals.org/ | Community Tutorial (cross-check only) | Not yet |
| Dawn (Chrome WebGPU impl) | https://dawn.googlesource.com/dawn | Implementation Reference | Not yet |
| wgpu (Firefox WebGPU impl) | https://github.com/gfx-rs/wgpu | Implementation Reference | Not yet |

## Verification Rules

1. **Primary sources ONLY**: Official W3C/gpuweb specs > MDN > vendor docs > official samples
2. **NEVER use**: Random blog posts, unverified StackOverflow answers, AI-generated content without verification
3. **Version-check**: WebGPU 1.0-stable spec. Chrome 113+, Safari 18+, Firefox 141+
4. **Date-check**: Note last verification date per source
5. **Cross-reference**: If spec is sparse, verify against MDN and official samples
6. **WebFetch**: ALWAYS use WebFetch to verify against latest official documentation (D-006)
7. **Framework-agnostic**: This package covers the native WebGPU API + WGSL only. NO Three.js, Babylon.js, TSL, or @react-three/fiber wrappers (D-008)

## Source Addition Protocol

When discovering a new source during research:
1. Verify it's official or maintained by core team
2. Add to appropriate table above
3. Set "Last Verified" to current date
4. Record in LESSONS.md if the source revealed significant insights

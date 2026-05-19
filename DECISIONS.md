# Architectural Decisions

Numbered decisions (D-XXX) with rationale. Immutable once recorded — new decisions can supersede but never delete old ones.

---

## D-001: English-Only Skills

- **Date**: 2026-05-19
- **Decision**: All skill content MUST be in English only.
- **Rationale**: Skills are instructions FOR Claude, not for end users. Claude reads English and responds in the user's language. Bilingual skills double maintenance with zero functional benefit. Proven in ERPNext (28 skills) and Blender-Bonsai (73 skills).
- **Consequence**: No translations needed. All descriptions, code comments, and documentation in English.

---

## D-002: MIT License

- **Date**: 2026-05-19
- **Decision**: Project uses MIT License.
- **Rationale**: Most permissive license, maximizes adoption. Consistent with OpenAEC Foundation standards.
- **Consequence**: No commercial restrictions. Community-friendly.

---

## D-003: SKILL.md Under 500 Lines

- **Date**: 2026-05-19
- **Decision**: SKILL.md files MUST be under 500 lines.
- **Rationale**: Keeps main skill focused on decision trees and quick reference. Heavy content belongs in references/ directory. Proven optimal in ERPNext (180-427 lines per skill).
- **Consequence**: Complex topics split between SKILL.md (quick reference + patterns) and references/ (complete API, examples, anti-patterns).

---

## D-004: 7-Phase Research-First Methodology

- **Date**: 2026-05-19
- **Decision**: Follow the 7-phase research-first development methodology.
- **Rationale**: Proven in ERPNext (28 skills), Blender-Bonsai (73 skills), and Tauri 2 (27 skills). Research prevents hallucination. Deterministic skills require deep understanding.
- **Consequence**: No skill creation without prior deep research. Phases are sequential with defined exit criteria.

---

## D-005: ROADMAP.md as Single Source of Truth

- **Date**: 2026-05-19
- **Decision**: ROADMAP.md is the ONLY place for project status.
- **Rationale**: Multiple status locations cause drift and "which is current?" confusion. Single source of truth enables reliable session recovery.
- **Consequence**: Never duplicate status in CLAUDE.md or other files. All status references point to ROADMAP.md.

---

## D-006: WebFetch for Research Verification

- **Date**: 2026-05-19
- **Decision**: Use WebFetch to verify all code examples against latest official documentation.
- **Rationale**: Technology APIs evolve. Training data may be stale. WebFetch ensures latest official docs are consulted, not outdated cached knowledge.
- **Consequence**: All code examples must be verified against current official documentation before inclusion in skills.

---

## D-007: GitHub Publication Under OpenAEC Foundation

- **Date**: 2026-05-19
- **Decision**: Publish all skill packages under the OpenAEC Foundation GitHub organization.
- **Rationale**: Centralized, consistent branding. Community ownership. Discoverability.
- **Consequence**: All repos follow OpenAEC naming conventions and include social preview banners with OpenAEC branding.

---

## D-008: Framework-Agnostic Scope (Native WebGPU + WGSL Only)

- **Date**: 2026-05-20
- **Decision**: This package covers the native WebGPU JavaScript/TypeScript API and the native WGSL shader language ONLY. It explicitly excludes Three.js, the Three.js Shading Language (TSL), Babylon.js, and `@react-three/fiber`.
- **Rationale**: `dgreenheck/webgpu-claude-skill` already covers Three.js + TSL. Overlapping that scope adds maintenance cost with no differentiation. Pure spec-level coverage serves developers working directly against the WebGPU API and the broadest set of downstream frameworks.
- **Consequence**: All code examples use `navigator.gpu`, raw `GPUDevice` calls, and hand-written WGSL. No engine-specific abstractions. README states this positioning explicitly.

---

## D-009: Six-Category Model (Standard 5 + wgsl)

- **Date**: 2026-05-20
- **Decision**: Use the standard 5 categories (core, syntax, impl, errors, agents) plus one extra `wgsl/` category.
- **Rationale**: WebGPU splits cleanly into a host-side JS/TS API and a device-side shader language. WGSL is large enough (types, address spaces, three shader stages, builtins) to warrant its own category rather than diluting `syntax/`.
- **Consequence**: Skill naming `webgpu-wgsl-{topic}`. Directory `skills/source/webgpu-wgsl/`. Dependency chain becomes `core → syntax → wgsl → impl → errors → agents`.

---

## D-010: 35-Skill Scope, Phase 4 Conditional Skip

- **Date**: 2026-05-20
- **Decision**: The definitive package is 35 skills across 6 categories (core 6, syntax 7, wgsl 8, impl 9, errors 3, agents 2). Phase 4 (per-skill topic research) is performed ONLY when a batch needs depth beyond the Phase 2 vooronderzoek; otherwise it is skipped and the batch goes straight to skill creation against the vooronderzoek reference.
- **Rationale**: The Phase 2 vooronderzoek is 9560 words, dense, and fully WebFetch-verified against W3C/MDN/gpuweb sources. Re-researching every skill duplicates verified work. The Docker package established this skip-pattern (L-001): when deep research is comprehensive, per-skill research adds cost without value.
- **Consequence**: The masterplan's per-skill prompts reference numbered vooronderzoek sections (PART A/B/C). Topic-research files in `docs/research/topic-research/` are created only for skills whose batch is flagged as needing extra depth.

---

## D-011: WebGPU Version Baseline Corrected

- **Date**: 2026-05-20
- **Decision**: The supported version baseline is WebGPU 1.0-stable on Chrome 113+, Safari 26+, Firefox 141+.
- **Rationale**: The bootstrap workspace inherited an inferred label of "Safari 18". Phase 2 research verified that WebKit shipped WebGPU in the Safari 26 / iOS 26 family (mid-2025). The inferred label was wrong.
- **Consequence**: All skills, README, and banner use "Safari 26+". Skills annotate feature-gated APIs (`shader-f16`, `timestamp-query`, `subgroups`) explicitly because vendor support diverges.

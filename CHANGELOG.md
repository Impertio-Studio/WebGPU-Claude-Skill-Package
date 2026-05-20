# Changelog

All notable changes to the WebGPU Skill Package.

Format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] - 2026-05-20

Initial release. 35 deterministic Claude skills for WebGPU 1.0-stable and WGSL.

### Added
- Initial repository structure and core files (Phase 1)
- Raw masterplan with ~31-skill topic inventory across 6 categories (Phase 1)
- SOURCES.md populated with W3C, MDN, and gpuweb WebGPU and WGSL references (Phase 1)
- 9560-word deep-research vooronderzoek, 36 WebFetch verifications (Phase 2)
- Definitive masterplan: 35-skill inventory, 15 refinement decisions, 12-batch plan (Phase 3)
- 35 deterministic skills across 6 categories, each with SKILL.md and 3 reference files (Phase 5):
  - webgpu-core (6), webgpu-syntax (7), webgpu-wgsl (8), webgpu-impl (9), webgpu-errors (3), webgpu-agents (2)
- All 35 skills pass the 5-validator quality gate (frontmatter, language, line-count, structure, em-dash)

### Changed
- Version baseline corrected from the inferred "Safari 18" to the verified "Safari 26+" (Phase 2)

### Decisions
- D-008 framework-agnostic scope (native WebGPU API and WGSL only, no Three.js/TSL)
- D-009 six-category model (standard 5 plus wgsl)
- D-010 Phase 4 conditional skip (dense verified vooronderzoek)
- D-011 WebGPU version baseline (Chrome 113+, Safari 26+, Firefox 141+)

### Validation
- Phase 6: 5-validator suite all pass, automated audit 100%, functional sample-test 6/6 pass
- Phase 6.5: package.json agents.skills[] manifest, agents/openai.yaml, INDEX.md catalog
- Phase 7: README, social preview banner (1280x640), v1.0.0 release

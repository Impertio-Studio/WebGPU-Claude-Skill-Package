# Lessons Learned

Observations and findings captured during skill package development.

---

## L-001: Parallel research agents on separate fragment files

- **Date**: 2026-05-20 (Phase 2)
- **Lesson**: Phase 2 deep research split across 3 parallel opus agents, each writing its own `docs/research/fragments/research-*.md`, avoided all file conflicts and produced a 9560-word vooronderzoek fast. The orchestrator merged the fragments and consolidated the "Newly Discovered Sub-Topics" lists.
- **Apply**: For research-heavy phases, split by sub-domain, give each agent a distinct output file, merge centrally. Never let two agents write the same file.

---

## L-002: validators are workspace-root tools

- **Date**: 2026-05-20 (Phase 5)
- **Lesson**: `validate-structure.js` checks for repo-root files (CLAUDE.md, ROADMAP.md, README.md, LICENSE). Run against a single skill folder it reports false "missing root file" failures. The first batch's agent prompts wrongly told agents to run validators per-skill-folder; all three agents independently flagged the issue.
- **Apply**: ALWAYS run the 5 validators as `node <script> .` from the workspace root. The batch quality gate runs them from root. Fixed in the Batch 2 onward agent prompts.

---

## L-003: in-process Agent batches are session-limit recoverable

- **Date**: 2026-05-20 (Phase 5)
- **Lesson**: Phase 5 ran 35 skills as 12 in-process opus Agent batches of 3. Batch 11 hit a global session limit mid-run: each agent had finished its SKILL.md but not all reference files. The agents were resumed via `SendMessage` to their agent IDs ("resumed from transcript in the background"), and they completed the missing files with full prior context.
- **Apply**: In-process Agent batches scale cleanly and survive interruptions. On a partial batch, check which files exist, then resume the specific agents by ID rather than respawning from scratch.

---

## L-004: sweep agent output for stray closing tags

- **Date**: 2026-05-20 (Phase 2)
- **Lesson**: One research agent's output file ended with stray `</content>` and `</invoke>` tags leaked from the agent's own tool-call formatting. These were appended into the merged vooronderzoek before being caught.
- **Apply**: After an agent writes a file, sweep for stray XML/tool artifact lines before merging or committing.

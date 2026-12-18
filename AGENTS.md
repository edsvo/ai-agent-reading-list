# Agent instructions

## Project

This repository contains a single curated reading list, [`README.md`](README.md), for engineers building AI agents, with an emphasis on coding agents. There is no build, test suite, or code to maintain. Edits are editorial: the page explains what each source contributes, how it was received, and where its claims are limited.

Keep all project instructions in this file. Do not add scripts, workflows, or other tooling unless the user explicitly asks for them; run verification ad hoc with available shell and web tools.

## Editing rules

- Edit `README.md` directly and preserve its existing structure: `#` title, `##` sections, `###` entries, `## Contents`, `## A note on the selection`, the reference-definition block, and `## License`.
- Every `###` entry uses this shape:

  ```markdown
  ### Entry title

  _Author, Organization, Month Year._

  Summary paragraph.

  Reception, caveat, cross-reference, or "read it alongside" paragraph.
  ```

  The metadata line must carry a date year or an `accessed Month Year` date. Some entries use a second short paragraph rather than a full reception note; every entry should have at least two body paragraphs.
- Use sentence-case headings (except for published source titles) and reference-style links (`[label][ref]` with `[ref]: URL "Title"` definitions collected near the bottom). Do not use bare URLs.
- Internal links use anchors matching GitHub heading slugs (for example, `#skill-authoring`).
- Keep Contents aligned when top-level `##` sections change.
- Match the existing voice and terminology: concise, declarative paragraphs; italicized key terms at first use where the page already does so; em dashes and straight apostrophes as used in the file.
- Preserve intentional inline HTML: `<cite>` for standalone titles and `<b>` for UI labels where the page already uses them.
- Keep the page's established style rules: avoid directional document references such as "above" or "below", prefer active voice, and avoid "should", contrastive "while", causal "since", and informal "docs".
- Split long paragraphs rather than letting them run past roughly five sentences.
- Entry depth follows relevance to coding agents: coding-agent sources may run longer; foundational papers and reference documents stay shorter.

## Claims and dating

- Link every factual claim about a source to that source or another available reference. If a reception or evaluation statement has no linked source, frame it explicitly as the author's assessment; the selection note states that unlinked reception notes are the author's assessment.
- Never invent URLs, publication dates, venues, authors, benchmark numbers, or quotations. Verify against the linked source before changing a fact.
- Label provider-reported benchmarks and self-reported results as such, and keep existing caveats about single-case or non-controlled evidence.
- Date volatile claims. Any metric, adoption status, version, or "current" state gets an explicit `As of Month Year` stamp using the month the claim or source was checked; do not leave time-sensitive claims in the unqualified present tense.
- Do not update an `accessed` date unless you actually fetched and checked that link. Leave older access dates as historical records otherwise.
- Time-sensitive items to re-check on every review include the EU AI Act implementation timeline and its phase-in qualifier, course syllabus references, dated snapshots such as the LLM Wiki star count, and version or revision numbers in metadata lines.
- Only update the "Last reviewed" line after a full review pass has completed and its checks pass.

## Verification before finishing an edit

Run these checks with the available tools; they should be done freshly each time rather than assumed:

1. **Reference integrity:** Confirm every `[text][ref]` reference has a matching `[ref]:` definition and every definition is used. Confirm every internal `#anchor` matches a heading.
2. **Entry shape:** Confirm every `###` entry has an italic metadata line with a year or `accessed` date and at least two body paragraphs. Confirm headings are not duplicated and levels are not skipped.
3. **Time-sensitive audit:** Search for `As of`, `accessed`, `current`, `latest`, `now`, `recent`, `since`, version patterns, and four-digit years. Review each hit and confirm it is either a historical fact tied to a source or an explicitly dated snapshot.
4. **Source check:** Fetch or open the links associated with changed claims when web tools are available. If a fetch fails, say so instead of claiming verification.
5. **Diff review:** Inspect the diff to ensure only intended wording changed and no unrelated links or sections were altered.

Useful shell checks (adapt as needed; do not save them as repo files):

```bash
grep -nE '^(##|###) ' README.md
grep -n '^\[[^]]*\]:' README.md
grep -nEi 'as of|accessed|current|latest|\bnow\b|recent|since|version|[0-9]{4}' README.md
git diff -- README.md
```

## Style reviews

The maintainer periodically requests a style review of `README.md` using a private set of style-review skills that is not part of this repository and may vary by environment. If the requested skills are not available, say so rather than approximating a style review. When a style review is requested:

- Run only the skills the user names; if none are named, run every available style-review skill.
- Delegate the review to parallel subagents, one skill or at most two related skills per subagent. The skills are large; loading several in the main conversation crowds out the document, so isolate them in subagents. Use read-only subagent types where available; otherwise instruct each subagent not to edit files. Tell each subagent to invoke its assigned skill(s) (using the harness's skill mechanism where available), audit `README.md`, and return only concrete, actionable findings—line number, exact current text, rule violated, and proposed replacement—plus a separate short list of borderline items. Tell it to omit things already compliant.
- Suggested grouping: pair closely related skills (for example, language mechanics together, formatting and markup together, terminology and naming together) and keep broad or unusually large skills on their own. Adjust to the skills actually available.
- Wait for all reports before editing so line numbers stay valid. Deduplicate findings, resolve conflicts in favor of the document's established voice and note any skill guidance intentionally not applied, then apply high-confidence changes yourself in one pass. Report borderline findings separately instead of applying them automatically.
- Verify each subagent can use its assigned skill(s). If subagents are unavailable or cannot invoke the skill, process one skill at a time and record its findings separately; use a fresh session if the harness supports it (or ask the user to start one), and compact context between skills when possible.
- After applying changes, run the verification checks above, summarize the changes, and leave them uncommitted unless the user asks to commit.

## Review cadence and approvals

- Review the page quarterly, or whenever the user asks for an update. A full review means checking live dates, links, and time-sensitive statements, then updating "Last reviewed" if everything passes.
- You may make mechanical or clearly supported edits directly: fixing broken references or anchors, formatting consistency, correcting typos, adding a verified cross-reference, or dating a claim after checking it.
- Ask for human review before adding or removing a source, changing the section structure, editing `AGENTS.md`, changing the Contents, or revising a substantive interpretation of a source.
- Do not commit or push unless the user asks. When asked to commit, work on a branch, keep the commit focused, and summarize what was verified in the commit message or accompanying note.

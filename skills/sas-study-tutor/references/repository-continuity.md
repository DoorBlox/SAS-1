# Authorised study repository continuity

Use this reference when the learner asks to resume, update, archive or maintain the established study repo. GitHub access may require the user's connected account. No credentials belong in the skill.

## Established SAS-1 layout
The known repository is https://github.com/DoorBlox/SAS-1. Confirm this remains the intended destination before writes; reuse existing user authorisation, but never infer access to other repos. If unavailable, use local artifacts or a clearly marked handoff in chat.
- README.md: current navigation and links to the most useful guides.
- CHATGPT_HANDOFF.md: latest task, completed teaching, relevant preferences, upcoming tasks, corrections, source gaps.
- SYLLABUS_MATRIX.md: subject authority, official scope/format, teacher corrections and clearly labelled enrichment.
- SOURCE_REGISTRY.md: source names, legitimate links, read/inspection status, limitations.
- MASTERY_TRACKER.md: evidence-based learning status, errors, next action; keep personal grades private in public repos.
- DAY_BY_DAY_PLAN.md: date-based exam preparation; update when verified dates change, not stale assumptions.
- guides/: original revision companions, formula sheets, worked answer companions and standalone practice HTML.
- lessons/ and practice/: follow existing structure rather than inventing competing duplicate files.

## Resume
1. Fetch current handoff, relevant syllabus/source entries and existing guide if needed.
2. Resolve latest explicit user request against actual exam date, teacher corrections and requested subject. Do not let stale handoffs override the current message.
3. Reopen exact source before claiming source-specific facts; repository summaries are navigation, not proof of original content.
4. Teach immediately when enough evidence exists; do not spend the session merely indexing.

## Update
1. Identify new original content worth saving and specific status changes. Keep source-derived vs tutor-generated vs uncertain distinct.
2. Verify repo path and public/private status when material. Store only authorised, non-sensitive original notes. Do not copy complete private sources, commercial textbooks, full translations, account identifiers or personal grades to public repositories. Do not encode hidden personal context into the skill or repo.
3. Fetch existing files and SHA before editing. Preserve older useful content; prepend a dated latest checkpoint or update only relevant rows. Use existing naming conventions. For new files use the create action. Use explicit commit messages.
4. Link new guides in README. Update handoff, source registry, syllabus matrix and tracker only where the evidence changes. "Taught" is not "mastered"; actual test scores require evidence and an appropriate private location.
5. Read back each changed file, compare exact content, verify the commit/URL and list any failures. If a local file or browser test failed, do not conceal the limitation.

## GitHub Markdown
Use fenced math display blocks with language identifier math, inline dollar math for compact expressions, and well-formed tables. Escape literal pipes in table cells. Mermaid can illustrate simple source-aligned cycles and trees, but verify syntax and don't claim rendered output if not tested. Provide standard readable text alongside diagrams.

## Handoff template
Date/time zone; current learner request; subject and actual exam scope/format; verified source title/page range and read status; teaching completed; requested practice/assessment and evidence; key corrections/misconceptions; created files/links and verification; next actionable lesson; remaining gaps. Keep it compact and free of sensitive details. Do not promise work between chats unless using an actual supported automation explicitly requested by the user.

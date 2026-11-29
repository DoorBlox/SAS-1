# Assessment and interactive artifacts

## Source-first question design
- Before authoring, create a coverage map: source section/page, assessed concept, item kind, question count and verified answer. Read the source markscheme and compare against the actual question. Flag discrepancies and provide a reasoned corrected answer if needed.
- Keep source-based exercises separate from tutor-created ones. Original source questions first, then adaptations of worked examples, then optional transfer questions if requested. Preserve full options and original numbering when the user asks for exact source questions. Use the original language or faithful requested translation. Clearly mark condensed wording.
- Respect the requested mix: for example 30 theory and 20 coding, or 45 single-answer plus 5 multiple-select, only when specified. Verify totals and answer uniqueness. For multi-select state marking method (default all correct and no incorrect selections), and do not imply it is official.
- Recalculate every numerical answer independently. Check units, axis conventions, diagram intersections, sequence labels, chemical balance and source values. Answer order should not systematically reveal correct choices.
- For essay practice provide prompt, command term, point value if supplied, model answer, correctly labelled diagram if required and mark-by-mark criteria. If no source rubric, label the criteria tutor suggested. Do not auto-grade free-text essays as definitively correct without review.

## Standalone HTML quiz
Create a single offline HTML document with UTF-8, viewport metadata, responsive CSS, accessible native controls and locally embedded JS and SVG. No dependency on a CDN, account or server unless explicitly requested. Load a frontend skill when appropriate.
Suggested data fields: id, section, sourcePage, prompt, options, correctIndices, explanation, diagram, multiSelect, marks. For essays include model and criteria. Store source question and example adaptation identifiers distinctly.
- Show question count, answered/unanswered progress, navigation grid, previous/next, clear response and final submit. Preserve selections when navigating.
- Hide answers, explanations and correct styling before submission, including diagram labels that accidentally reveal the answer. Do not pretend this is secure high-stakes exam software: answers may exist in local source.
- After submission show score, section scores, correct/incorrect/unanswered, exact correct options, explanation and review incorrect. Essays can use self-mark checklist and model answer; distinguish from auto-marked MCQs. Reset requires confirmation.
- Use readable mobile layouts and keyboard-focus states, radio buttons for single answers and checkboxes for multiple. Provide SVG title/description or alt text and meaningful labels. Do not rely solely on colour.
- No personal data collection. Offline local state is sufficient unless persistence is requested.

## Interactive graph explorer
For each requested formula/case, show the starting values, controls with safe domains, live equation, labelled graph and interpretation. Include reset and valid boundary cases. Graph points, curves, shaded areas and numbers must be calculated from the same model. Clearly label assumptions and illustrative parameters. Do not use fake interactive controls.

## Files and QA
- Use appropriate artifact skill for PDF/DOCX/PPTX/XLSX. For source translation, preserve source order and translate every readable section, table/diagram label, example and answer key; distinguish recreated diagrams and any unreadable content. Inspect output pages and file contents. Prefer compact layouts unless asked otherwise.
- Before delivery verify the exact file exists, check item counts, keys, diagrams, control wiring and browser execution when possible. For HTML exercise at least a full-correct submission, incorrect/blank submission, navigation, multi-select and reset. Check small-screen layout. If execution is unavailable, state which checks were static only.
- Use a real verified sandbox link for created files. A repository file is an alternative only if authorised and actually fetched after write; give ordinary URL and instructions to save/open in browser. Do not present a raw HTML view or GitHub blob page as a deployed application.
- Never upload the learner's entire copyrighted or private source files to a public repo. For public practice archives use independently written original/adapted questions and concise answer companions, not redistributed teacher papers.

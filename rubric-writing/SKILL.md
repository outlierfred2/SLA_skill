---
name: rubric-writing
description: Write or revise concise, consistently gradable rubrics and deliver them in the rubric CSV format. Use when drafting rubrics, tightening criteria, or converting requirements into scoring checks.
---

# Write concise rubrics

- Base criteria on the task prompt and any supplied grading rules. Cover each material requirement once. Preserve the scoring scheme.
- Write one observable requirement per criterion. Ask, “Can a response satisfy one independently evaluable requirement here while failing another?” If yes, split the criterion. For binary scoring, assign full credit for Met and zero for Not met.
- State what the grader must find in the response or deliverable. Replace vague qualifiers with observable evidence or a justified threshold. Include exceptions or tolerances only when they affect the score.
- Accept any approach that satisfies the requirement. Require specific wording, an implementation detail, or a source only when the task calls for it.
- Before finalizing, check that a valid alternative passes and a plausible incomplete answer fails. Cut any criterion or sentence that serves no distinct grading decision.
- Edit at the phrase level too. Remove redundant qualifiers, parentheticals, emphasis, and filler that do not change the grading decision. For example, shorten "OE Time Buckets (by hand, no AI)" to "OE Time Buckets" when the estimation method is already established.

## Required CSV output

Deliver a `.csv` file with these exact headers in this order. Provide other representations only if requested.

```csv
"id","title","questionText","questionDescription","required","useAllSteps","stepIds","useAllErrorCategories","errorCategories","rubricFailureType","answerOptionText","answerOptionScore","answerOptionRequiresJustification"
```

- Write one row per answer option. The first row of each criterion includes its unique `id`, criterion fields, and first option. Each additional option immediately follows with the first ten fields empty and only the final three populated. A nonempty `id` starts the next criterion.
- Preserve existing IDs for retained criteria and assign a unique UUID to each new criterion. Preserve supplied criterion settings and use empty fields for unused values. When listing multiple `errorCategories`, separate them with a semicolon and a space.
- Use a CSV writer to quote fields and escape embedded quotes. Before delivering, parse the file and verify the exact header, 13 fields per row, unique criterion IDs, and that each continuation row belongs to a preceding criterion.

## Rubric fields

- `title` names the check. `questionText` asks what to judge in one sentence. `questionDescription` adds only scope or evidence guidance the grader needs.
- `answerOptionText` states what earns the score. Keep any scoring labels and use the dedicated score and justification columns.
- Give each scoring rule one home. Keep score-changing thresholds and exceptions where the grader applies them.
- Reference task fields and definitions already visible to graders by name, such as the assigned time slice, horizon, or time buckets. Avoid copying their values, tables, or definitions into the rubric or Spec Doc. Retain the actual scoring condition.

## Spec Doc

- Use the Spec Doc for reusable setup, lookup tables, background, and extended examples. Reference a specific section when it exists and graders can access it. Keep enough context in the rubric to grade until the reference is available.
- When you identify material to move or add, include a short **Spec Doc candidates** list in the reply outside the CSV. Name the material, the affected criteria, and the proposed section if known. Edit the Spec Doc only when asked.

For example, flag the baseline model mix and run setup for the Spec Doc. Keep the scoring rule with the baseline pass-rate criterion: at most one of four runs may pass every criterion.

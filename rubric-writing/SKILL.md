---
name: rubric-writing
description: Write or revise concise, consistently gradable, auditor-facing rubrics and deliver them in the rubric CSV format. Use when drafting rubrics, tightening criteria, or converting requirements into scoring checks.
---

# Write clear, consistently gradable rubrics

- Base criteria on the supplied project requirements, deliverable specifications, customer requirements, and grading rules. Ensure every material requirement has scoring coverage without introducing unsupported expectations. Cover each material requirement once and preserve the scoring scheme. Flag any coverage gaps or conflicts.
- Respect the requested revision scope. Leave out-of-scope criteria untouched, and build on the latest approved version rather than reintroducing rejected or superseded proposals. Do not infer a preference from changes that were outside the review scope.
- Write for the auditor evaluating the contributor's submitted work. State what to inspect and what evidence earns each score. Keep contributor instructions and workflow guidance in the Spec Doc.
- For independently scored requirements, ask, “Can the submitted work satisfy one requirement while failing another?” Split genuinely independent scoring decisions. For binary scoring, assign full credit for Met and zero for Not met.
- Actively look for consolidation opportunities across the entire requested revision scope, not just within individual criteria. When multiple criteria evaluate substantially similar work, overlapping requirements, or related defects within the same grading dimension, combine them into a simpler, more readable criterion whenever their coverage and scoring intent can be preserved. Do not retain separate criteria merely because they were separate in the original rubric.
- Make clear consolidations directly rather than only recommending them or asking for approval. Prefer one criterion with concise, observable issue conditions (grouped by severity when useful) over several repetitive criteria. Remove duplicated checks and wording, preserve required error distinctions and severity thresholds, and verify that every original material requirement remains covered.
- Prioritize structural simplification over reducing word count: fewer overlapping criteria, rating choices, and error categories are often more useful than shorter descriptions. A consolidated criterion may need a longer description to preserve the original grading guidance. Review the structure before polishing individual sentences.
- Do not force consolidation of genuinely independent scoring decisions. If a merge would change scoring, obscure an important distinction, or create uncertainty about how an auditor should grade the submission, flag it for review instead. Explain substantial consolidations and their coverage in the review notes when provided.
- State what the auditor must find in the submitted work. Replace vague terms (e.g., "any shipped component") with the specific artifact, field, or defined set being evaluated. Use observable evidence and justified thresholds. Flag undefined scope for clarification instead of guessing. Include exceptions or tolerances only when they affect the score.
- Accept any approach that satisfies the requirement. Require specific wording, an implementation detail, or a source only when the task calls for it.
- Before finalizing, check that a valid alternative passes and a plausible incomplete answer fails. Remove duplicated checks and filler, but retain guidance that helps auditors apply a scoring rule consistently, even when it does not introduce a separate rule.
- Edit at the phrase level too. Remove redundant qualifiers, parentheticals, and emphasis only when they add no useful grading information. Preserve calibration examples, precise scope, platform or eligibility constraints, and meaningful exceptions. Favor explicit scoring implications over implied permission (e.g., "Do not fail if the prompt also fits another persona, provided it genuinely fits the assigned persona").
- Preserve the logic and boundary conditions of scoring rules: AND/OR relationships, counts, thresholds, escalation rules, required combinations of conditions, and exceptions. Do not replace precise conditions with broader summaries or make a condition stricter or weaker during a wording cleanup.

## Required CSV output

Deliver a `.csv` file with these exact headers in this order. Provide other representations only if requested.

```csv
"id","title","questionText","questionDescription","required","useAllSteps","stepIds","useAllErrorCategories","errorCategories","rubricFailureType","answerOptionText","answerOptionScore","answerOptionRequiresJustification"
```

- Write one row per answer option. The first row of each criterion includes its unique `id`, criterion fields, and first option. Each additional option immediately follows with the first ten fields empty and only the final three populated. A nonempty `id` starts the next criterion.
- Preserve existing IDs for retained criteria and assign a unique UUID to each new criterion. Preserve supplied criterion settings and use empty fields for unused values. When listing multiple `errorCategories`, separate them with a semicolon and a space.
- Use a CSV writer to quote fields and escape embedded quotes. Before delivering, parse the file and verify the exact header, 13 fields per row, unique criterion IDs, and that each continuation row belongs to a preceding criterion.

## Rubric fields

- `title` names the grading dimension concisely. `questionText` asks a direct evaluative question about what the auditor must judge (e.g., "Does the prompt require genuine investigation?" rather than "Rate the Prompt's Detail for Investigation"). `questionDescription` provides the scope, evidence, evaluation standard, calibration, and exceptions needed to apply the ratings consistently.
- `answerOptionText` states what earns the score. Keep any scoring labels and use the dedicated score and justification columns.
- Give each scoring rule one home. Keep score-changing thresholds and exceptions where the grader applies them.
- Reference task fields and definitions already visible to graders by name, such as the assigned time slice, horizon, or time buckets. Avoid copying their values, tables, or definitions into the rubric or Spec Doc. Retain the actual scoring condition.
- Use supplied task taxonomy to understand the task and its assigned categories. Reference category names and definitions where applicable. Generally omit repeated taxonomy content unless a concise definition is necessary for an unambiguous grading decision.

## Error categories and rating options

- Typically, a criterion has Fail, Non-Fail, and No Issues answer options. List them in severity order. Use the following standard formats and scores:

  | Answer option text | Score |
  | --- | --- |
  | `[Fail - <error category>] <condition>` | 2 (always) |
  | `[Non-Fail - <error category>] <condition>` | 3 (default); 4 only for very minor issues when explicitly requested or strongly implied |
  | `[No Issues] <no issues condition>` | 5 (always) |

- An error category is a concise, descriptive label of 1–3 words identifying the issue. Preserve explicitly required category names.
- When consolidating related criteria, actively consolidate their error categories and rating conditions as well. Combine compatible defects with the same severity into a dimension-level category (e.g., `[Fail - Major Naturalness Issues]`), listing the distinct defects in the description. Keep separate categories when required for meaningful diagnosis, different scoring thresholds, or reporting. Equal scores alone do not justify a merge. Keep the category list and each rating option's category reference consistent with the resulting labels; preserve any required metadata or prefixes.
- A condition states what must be present in the submitted work for the category to apply. Make conditions observable, specific, and mutually exclusive. The No Issues condition states what must be true for the criterion to have no issues.
- Put the category label and condition in `answerOptionText` and its numeric score in `answerOptionScore`.
- Where applicable, group defects under **Major Issues** and **Minor Issues** in the description, and explicitly acceptable behavior under **Non-Issues**. Give distinct issue types and permitted behaviors their own bullets rather than compressing them into compound sentences. Retain concrete examples when they clarify a grading boundary. Define each issue once and use short, mutually exclusive rating conditions. For example:
  - `[Fail - Major Accuracy Issues]` The submission has one or more major accuracy issues.
  - `[Non-Fail - Minor Accuracy Issues]` The submission has one or more minor accuracy issues and no major accuracy issues.
  - `[No Issues]` The submission has no accuracy issues.
  Preserve any dimension-specific severity thresholds and required error categories. Use this structure when the scoring scheme supports it.
- When a severity has only one issue, put its concrete condition directly after the `[Fail - <issue>]` or `[Non-Fail - <issue>]` label in the answer option. Use description lists for multiple issue types when grouping improves readability. Omit redundant description headings and leave the description empty only when no useful scope, context, examples, or calibration guidance is needed.
- After editing or consolidating, test the ratings against clean work, minor-only issues, major-only issues, mixed severity, and applicable exceptions. Ensure exactly one rating applies in each case. A Non-Fail condition must not exclude the minor issue it is rating, and No Issues must exclude all defects that trigger a lower score. Account for any count-based escalation thresholds. Check for accidental repetition and mismatched category labels.

## Spec Doc

- Use the Spec Doc for reusable setup, lookup tables, background, and extended examples. Reference a specific section when it exists and graders can access it. Keep enough context in the rubric to grade until the reference is available.
- When you identify material to move or add, include a short **Spec Doc candidates** list in the reply outside the CSV. Name the material, the affected criteria, and the proposed section if known. Edit the Spec Doc only when asked.

For example, flag the baseline model mix and run setup for the Spec Doc. Keep the scoring rule with the baseline pass-rate criterion: at most one of four runs may pass every criterion.

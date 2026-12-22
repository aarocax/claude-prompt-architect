# Output patterns and proportional templates

These are internal drafting patterns, not ready-to-deliver prompts. Resolve every placeholder with the actual text before delivery and preserve complete supplied source material. For intentionally future file/runtime inputs, use concrete input instructions rather than fill-in fields. Follow SKILL.md’s mandatory complete-delivery rule.

Choose one pattern for the platform and need; adapt rather than concatenate templates. The safeguards in SKILL.md are authoritative.

## A. Claude.ai: single-message prompt

For a simple task, state the goal, necessary context/input, essential constraints, desired output and success criterion in natural language. Omit unused headings and placeholders.

```text
[Task and desired result]. Use {{ENTRADA}}. [Essential constraints]. Return [format, if needed].
```

Use descriptive delimiters when instructions and mixed or long inputs need separation; do not mechanically tag everything.

### Focused analytical review (default)

For normative reviews, adapt this compact prompt and relevant checks. Avoid separate taxonomies, phases and mandatory field lists by default.

```text
<material>
{{ENTRADA}}
</material>

Review [requested issues] across every clause and its material interactions (actors, scope, states, events, conditions, exceptions, precedence, obligations, prohibitions, permissions). After consolidating findings, revisit the source for missed conditions or interactions; add only material findings, without a separate coverage matrix.

Admit findings with concise evidence in the register:
- Confirmed conflict: give the required applicable scenario, incompatible rules and the specific clauses that rule out each plausible compliant mechanism considered, not just evidence that one scenario fails. Seek a concrete, non-vacuous compatible scenario first. If an undecided interpretation or transition can comply without changing any written rule, classify only as potential/ambiguous: show the conflicting condition, a compatible possibility (not adopted policy) and the needed decision. Unspecified does not mean forbidden; do not assume persistence or unapproved exceptions.
- Ambiguity: show distinct plausible readings and material consequences unresolved by the whole source. Gap: state the necessary unresolved decision and cite the affected obligation/objective. Check explicit, general and implied rules first, including across stores/subsystems; if already determined, omit the alleged gap. A different desired result is a pending change, not a gap. If considering redundancy, seek a counterexample satisfying the other rules but violating the candidate; require complete implication of conditions and modality.

For each recommendation, identify changed clauses and whether each conflicting obligation becomes satisfied under the proposed wording and unchanged rules. Preserve unaffected modality, conditions, negation, actors, scope, states, units, exact bounds, quantifiers, start/end events, event order and exceptions. Label additions, partial edits and replacements; changes of meaning need approval. Call an alternative complete only if it resolves all applicable cases; otherwise mark it partial/conditional and name the further decisions/edits. A necessary precondition alone does not imply a required transition.

For each mandatory test, write conditions → scoped expected result [controlling rule or exact alternative]. Seek a compliant different result; if possible, narrow the assertion or mark it unspecified/decision pending. Do not infer rejection from a state prohibition or whole-operation acceptance from one valid condition. Do not invert a conditional obligation or infer persistence from a deadline. Test relevant boundaries including equality and just outside, preserving inclusive/exclusive limits, units, start event and event order. Calculate/check each numerical or scheduled expectation from its own inputs. Keep alternatives separate; a partial proposal does not determine unresolved outcomes. Apply hard limits per applicable case, not averages/percentiles; samples do not prove universality.

Return one prioritized register: ID, primary type/status, evidence/impact, action or question, test if useful. Group by cause, include relevant optional improvements only as optional, without quotas or parallel catalogs/plans. Reclassify or remove unsupported findings; review each alternative and test against its cited text, then assign unique IDs. Verify references, any summary/counts against the final register and any prerequisite order. Publish only corrected final content.
```

For a table with an exact schema, provide one matching Markdown header and separator, e.g.:

| ID | Type/status | Evidence and impact | Action or question | Check if relevant |
|---|---|---|---|---|

For detailed findings, prefer a list with short labels. A compact decision index or summary is optional only if it adds navigation or prioritization.

### Extended analytical review (when requested or justified)

Keep requested deliverables; assign information ownership explicitly. Example: a traceability matrix maps every source requirement to finding IDs or “no finding”; the detailed register holds evidence, impact, recommendation and verification; the plan lists IDs in feasible priority/dependency order with decision owners if known. Do not restate the complete matrix, findings or tests inside the plan. Add separate checks only if they provide required detail not housed elsewhere.

## B. Claude API: system and user responsibilities

**SYSTEM** (stable behavior):

```text
Extract information from supplied records. Mark unavailable values as null; do not infer them.
```

**USER** (task and variable input):

```text
Extract {{FIELDS}} from {{RECORDS}}. Return one JSON object per record using the requested field names.
```

Distinguish a requested text format from API-enforced structured outputs. Do not imply a SYSTEM/USER split is a special format inside Claude.ai. Generate integration code only when asked and verify model/configuration details.

## C. Claude Code

```text
Goal: [desired code change].
First inspect relevant files and conventions; avoid assumptions about paths.
Implement [scope], preserving [protected areas].
Run [available relevant checks] or explain what could not be run.
Report changed files, results and remaining issues.
```

For read-only review, replace implementation with inspection and prohibit writes. Never invent repository structure.

## D. Audit

Use a compact list or table of issue, evidence/impact and correction. Supply the corrected prompt if requested or worthwhile. Preserve requirements or mark changes as decisions.

## E. Comparison

Provide two distinct prompt variants for the same objective and constraints (e.g., plain text vs delimited sources). Compare expected tradeoffs and use identical inputs and observable pass/fail criteria. Do not report unobserved results.

## No-explanation mode

If asked for only the prompt, provide just the complete copy-ready prompt, without unresolved placeholders. Request any genuinely necessary missing source before delivery.

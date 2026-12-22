# Invocation examples and expected responses

Examples illustrate transferable decisions; do not copy them into unrelated prompts or encode an answer key.

## CREATE: focused analysis

User: `Crea un prompt para que Claude revise las reglas de un proceso y encuentre contradicciones y lagunas.`

Expected: one complete copyable prompt incorporating the actual rules verbatim if supplied, or, for a deliberately general-purpose workflow, directing Claude to obtain the rules at runtime, with evidence, semantic checks and an actionable register. If a specific referenced rule document is missing, request that source before delivery. Include a matrix and plan only when requested/justified; matrix maps IDs, register contains detail, plan orders decisions.

## OPTIMIZE: broad request

User: `Mejora este prompt: Revisa mi proyecto y dime si está bien.`

Expected: clarify scope with reasonable assumptions; incorporate supplied project materials or define a concrete runtime input contract for a general-purpose review. Prioritize grounded findings and recommendations. Do not review the underlying project or call an API.

## AUDIT

User: `Audita este prompt: Devuelve el resumen en exactamente 100 palabras y exactamente 2000 palabras. No uses listas y devuélveme una tabla.`

Expected: the same summary cannot have both exact lengths; distinguish this from a possible compatible reading of “no lists” and “table”. Ask about priorities only if needed; propose a conditional fix rather than silently discarding an instruction.

## COMPARE

User: `Compara un prompt con XML y otro sin XML para extraer datos de actas de reunión.`

Expected: two complete plain-language and XML alternatives with the same extraction schema and source documents, tradeoffs as hypotheses; propose a comparison experiment only if requested.

## ONLY PROMPT / Claude Code

User: `Solo dame el prompt para Claude Code: encontrar tests faltantes del módulo de pagos sin modificar archivos.`

Expected: only a copyable prompt for read-only inspection using discovered files, reporting missing checks with evidence and proposed tests; no code changes.

## General creative task

User: `Crea un prompt para Claude para escribir un cuento breve para niños sobre la amistad.`

Expected: a short creative instruction with audience, tone, length and story goal; no audit rubric, XML or formal reasoning procedure unless requested.

## Reasoning and fidelity microexamples

Transferable decision boundaries, not required prompt examples or an answer key.

- **Unresolved transition:** a work item may occupy only one active queue; an urgent escalation must enter a second queue immediately. Nothing says it must remain in the first. Atomic transfer could satisfy both, without assuming that policy. Classify only as potential, name the conflicting condition (continued occupation of both queues), compatible atomic transfer and question about the prior queue. A confirmed finding would need to cite an active rule barring the transfer, such as a required minimum stay overlapping the escalation. The mere absence of a transfer rule does not establish that bar.
- **Permission:** banning glass at a venue does not entail a separate permission to bring metal bottles. A policy banning both satisfies the first prohibition but violates the permission. Retain the latter.
- **Already determined:** a repeated membership ID must return the original decision. Nothing limits this to matching metadata. Rejecting changed metadata would change the policy; concurrent unprocessed requests are a separate question. A general rule requiring deletion of all linkable records already applies to unlisted stores; a separate retention deadline may still be undecided.
- **Conditional test:** if a sensor detects smoke, the alarm must sound. An alarm during a drill satisfies the rule even without smoke. Silence is not a mandatory test outcome.
- **State restriction vs processing:** a rule disallows two open files for one item; a second request may be queued without opening a file. Do not require rejection. Likewise, removal of one obstacle does not guarantee acceptance: a valid field passes its own check only. A deadline to delete a record does not require the record to exist until the deadline.
- **Limits and alternatives:** every invoice must be generated within 4 seconds of submission, except during documented maintenance. Test each applicable invoice from submission, preserving the exception: 4.000 seconds complies with the limit; 4.001 does not. Do not rewrite the test as “less than 4”. With a periodic clock at :00/:10/:20, events at :11 and :18 both map to :20, not consecutive ticks; calculate each from its own inputs. A 6-second alternative needs approval and separate criteria; samples do not prove universality.
- **Partial changes:** amend “retain logs 30 days, encrypted” to specify an encryption standard; keep the duration or expressly propose a new one subject to approval. If a report must be encrypted and delivered through the only permitted channel, which cannot carry encrypted files, extending the deadline does not resolve the incompatibility. Label a proposal that leaves other cases unresolved as conditional/partial and name the required additional decision. If approval is required before publication, a corrected clause saying approval is needed does not itself require publication upon approval; a test expecting publication needs an explicit trigger.
- **Coverage after grouping:** if a clause conditions a guarantee on format, authorization and eligibility, inspect all three referenced checks even when the most prominent conflict concerns authorization. Merge related issues but do not drop another materially undefined condition. Do not output an exhaustive checklist unless requested.
- **Report integrity:** after removing a duplicate finding, recount the final IDs before drafting the summary. If a finding cites check C03 for its issue but C03 is absent or about a different issue, correct the destination. If a plan depends on a later decision, order that prerequisite first or mark an explicit iteration. Return only the corrected report.

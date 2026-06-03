# Concept Rules

## Goal

Convert lecture material into a review tree that preserves conceptual structure better than ordinary summaries.

## What becomes a node

Prefer nodes for:
- named theories
- named principles
- named dimensions
- named stakeholder groups
- named stages or levels
- named strategies
- named case studies
- explicit exam steps

Do not create nodes for:
- filler teaching questions
- activity instructions unless the user wants coursework preserved
- duplicated recap bullets with no added structure
- long explanatory sentences that have no concept identity

## Parent-child rules

Use parent-child when:
- the child is a part of the parent
- the child is a subtype of the parent
- the child is a stage within the parent model
- the child is an application of the parent framework
- the child is a detail introduced later for the same concept

Use siblings when:
- items are parallel categories
- items are contrasted by the source
- items occupy equal positions in a matrix or framework

## Repetition rules

When the same concept appears again later:
- merge it if the later slide adds depth, examples, stages, or use cases
- keep a second occurrence only if the material is intentionally organized session-by-session and the user wants that fidelity

If a slide first presents a framework as a component list and later expands each component:
- treat the first appearance as the parent branch
- move the later detail under those listed components
- do not keep both a preview leaf and a second full sibling branch at the same level

Anti-pattern to avoid:
- `Key Components -> Ethical Issues`
- `Key Components -> Stakeholder Analysis`
- `Ethical Issues` again as a parallel sibling of `Key Components`

Correct structure:
- `Key Components`
- `Key Components -> Ethical Issues -> ...details`
- `Key Components -> Stakeholder Analysis -> ...details or review text`

Examples:
- `Code of Ethics` introduced once and later expanded: keep one branch and hang the later detail under it
- `Stakeholder Analysis` taught in Session 1 and revisited in Session 4: keep both only if the user wants session-preserving review trees

## Expansion-merge check

Before finalizing the tree, run this check mentally or explicitly:
- did the source first name a set of subcomponents
- did later slides expand those same subcomponents
- if yes, are the expanded branches nested back under the original parent

If the answer to the last question is no, the structure is wrong and should be repaired before output.

## Matrix rules

For 2x2 matrices:
- keep axes visible in some form if they matter
- keep the four quadrant labels parallel
- append strategy after the type if the slide pairs them directly

Example:
- `Supportive 支持型 -> Involve 参与`
- `Marginal 边缘型 -> Monitor 监控`

## Bilingual label rules

If the source uses both English and Chinese, keep both when doing so improves review value.

Prefer:
- `Justice Principle 公正原则`
- `Hypernorms 极度规范 / 超规范`

Avoid forced bilingual duplication if one side is absent from the source and would be low-confidence.

## Session-first vs synthesis-first

Default to session-first unless the user asks for a single merged knowledge tree.

Session-first:
- preserves the teaching sequence
- easier to compare with the original slides

Synthesis-first:
- merges repeated ideas across sessions
- better for final exam revision

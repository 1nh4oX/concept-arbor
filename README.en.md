# Concept Arbor / 树理成章

<p align="center">
  <img src="docs/images/icon.jpg" alt="Concept Arbor icon" width="180" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Codex-Skill-1f6feb.svg" alt="Codex Skill" />
  <img src="https://img.shields.io/badge/output-Collapsible%20HTML%20Tree-b25d31.svg" alt="Collapsible HTML Tree" />
</p>

<p align="center">
  Let linear slides grow back into the logic they were supposed to have.
</p>

<p align="center">
  A Codex skill for turning concept-heavy slides, PDFs, and lecture notes into collapsible HTML review trees.
</p>

<p align="center">
  <a href="README.md">中文 README</a> | English README
</p>

## Why This Exists

Many slide decks do not fail because they lack content. They fail because pagination flattens the relationships between ideas.

Slides are naturally linear: page 1, page 2, page 3.  
Knowledge is usually not linear. It behaves more like a tree, or several trees tangled together:
- some ideas are parent and child concepts
- some frameworks are parallel at the same level
- some pages define a concept early and only apply it much later
- some material on page 20 really belongs under a parent idea introduced on page 4

That is why the hardest part of reviewing concept-heavy material is often not "I never learned this."

It is:

**I saw it before, but it never turned into a structure in my head.**

Concept Arbor is built to reconnect those relationships.

Instead of merely extracting content, it reorganizes:
- inclusion relationships
- parallel relationships
- causal or inferential relationships
- framework-to-case attachment relationships

into a collapsible tree that helps the reader move from macro structure to micro detail, and back again.

## What Problem It Solves

Concept-heavy slides, especially those full of abstract terminology, frameworks, and parallel lists, often suffer from the same issue:

**slides are linear, but concept relationships are not.**

You can only read downward page by page, but actual understanding rarely works as "the next slide explains the previous slide."

More often:
- one page is really a sub-branch of a bigger concept introduced earlier
- another page looks new, but actually extends an old framework
- parallel concepts are forced into a fake top-to-bottom sequence
- some ideas need top-down reading, while others need constant level-switching

Concept Arbor turns those hidden relationships back into a visible hierarchy.

It does not simply "retell the slides." It helps the logic grow back.

## Example Output

![Concept Arbor example 1](docs/images/example.png)

![Concept Arbor example 2](docs/images/example2.png)

## What It Is

Concept Arbor is a Codex skill for dense lecture slides, course PDFs, DOCX notes, and other concept-first learning materials.

Its main job is simple:

**turn concept relationships into a tree.**

That means identifying:
- which ideas are parent concepts
- which items are parallel
- which items are stages
- which belong in a matrix or quadrant structure
- which cases serve which theories
- which repeated terms should be reattached to an earlier branch

In short, it acts like a:

**structural extractor for concept-heavy course material.**

## Best Fit

This skill is especially useful for:
- business ethics
- law and policy
- social science theory
- humanities courses
- management, governance, and organizational behavior
- any course with many definitions, many frameworks, and many parallel structures

It is a strong fit when the material is:
- terminology-heavy
- visually structured
- framework-dense
- difficult to review as plain sequential notes

## What It Produces

The default output is a standalone HTML review page with:
- a collapsible tree structure
- color-coded levels
- macro-to-micro navigation
- bilingual labels when useful
- short review-oriented explanations under nodes

There is one strict rule:

**node explanations must explain the knowledge point itself, not describe the tree node.**

Good explanation text answers things like:
- what the concept means
- how it differs from nearby ideas
- how it is used in analysis
- why it matters in the course

## Core Preferences

Concept Arbor strongly prefers:
- reading slides visually, not only through OCR text
- preserving matrices, stages, layers, and parallel relationships
- representing repeated concepts once and attaching later detail back to the original node
- using cases to support theory application rather than overwhelm the whole tree
- writing small-text explanations that are genuinely useful for review

## Repository Structure

```text
concept-arbor-skill/
├── README.md
├── README.en.md
├── docs/
│   └── images/
│       ├── example.png
│       ├── example2.png
│       └── icon.jpg
└── shu-li-cheng-zhang/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── collapsible-tree-template.html
    │   └── icon.jpg
    └── references/
        ├── concept-rules.md
        ├── detailed-mode.md
        └── output-spec.md
```

## Naming

Public-facing names:
- Chinese: `树理成章`
- English: `Concept Arbor`

Internal skill name:
- `shu-li-cheng-zhang`

So in practice:
- on GitHub, the project is `Concept Arbor`
- inside Codex, the skill is called with `$shu-li-cheng-zhang`



## One-Line Summary

If a normal summary "retells the slides,"
Concept Arbor tries to:

**rebuild the idea structure that linear slides flattened in the first place.**

## License

This project is licensed under the [MIT License](LICENSE).

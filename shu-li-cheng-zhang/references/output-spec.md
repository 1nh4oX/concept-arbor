# Output Spec

## Default deliverable

Prefer a single standalone HTML file.

The file should:
- open locally without a build step
- require no external dependencies
- render cleanly on desktop and mobile
- use collapsible branches
- support `Expand all` and `Collapse all`

## Tree data shape

Use a nested JavaScript data structure like:

```js
const data = [
  {
    label: "Session 1: Theme 主题",
    tag: "主题",
    open: true,
    children: [
      {
        label: "Framework 框架",
        desc: "Short review-oriented explanation.",
        children: []
      }
    ]
  }
];
```

Fields:
- `label`: required
- `tag`: optional
- `desc`: required for leaf nodes, recommended elsewhere
- `open`: optional default expanded state
- `children`: optional array of nested nodes

## Explanation rule

Use `desc` for short, study-oriented explanation under the node.

The `desc` should explain the knowledge point itself.

Do not use `desc` for UI commentary or tree-structure narration.

If the node is a leaf, `desc` should normally make the term revision-ready by covering definition, contrast, use, or importance.

## Styling priorities

Preserve:
- visible indentation
- level-specific color differences
- stable collapse behavior
- compact scanning for labels
- readable smaller text for detailed explanations

Avoid:
- giant cards for every leaf
- decorative effects that weaken scan speed
- hidden structure caused by insufficient indentation

## Interaction priorities

If the user says `全部折叠`, verify what they mean:
- collapse every branch
- or keep only the session titles visible

Match the requested behavior exactly.

## Quality bar

A strong output should let the user:
- compare frameworks quickly
- expand only the branch they need
- trace a concept back to its parent logic
- revise from macro to micro without rereading the original slides
- read a leaf node and still understand what that term is doing in the course

It should also avoid structural false siblings, especially when:
- a framework first appears as a named component list
- the same named components are later expanded in detail

Those expanded branches should be nested back under the earlier framework node rather than duplicated beside it.

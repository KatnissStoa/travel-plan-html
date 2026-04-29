# Travel Agent Pipeline: Single Query → Markdown Plan + HTML Page

This file documents the end-to-end execution order for the travel planning skill. Load it alongside `SKILL.md` when you need an explicit pipeline reference.

## Example Query

```text
Plan a 4 day 3 nights Jeju trip, day 1 arrive Jeju 2:30pm, day 4 leave 3:30pm.
```

## Execution Order (`tour_planner` → `html-gen`)

1. **`SKILL.md`** — Run the `tour_planner` skill to produce a user-facing Markdown itinerary.
2. Serialize the output into a **`TravelPlanHandoff` JSON** object conforming to `references/plan-handoff.schema.json`.
3. **Run `references/html-gen.md`** — takes the JSON as primary input and generates a single-file HTML page (same workflow, immediately after step 2).

## Output Location

Write to `output/` (sibling of this folder):

- `output/<slug>-plan.md`
- `output/<slug>-plan.html`

`<slug>` example: `jeju-4d3n`.

## Partial Output

If the user asks for only the plan or only the web page, execute only the corresponding step and produce only that file.

# K–12 math curriculum: topics, dependencies, sub-goals and misconceptions

A machine-readable map of school mathematics from Kindergarten to high school:

| | Count |
|---|---|
| Topics | 422 |
| Sub-goals (ordered steps inside a topic) | 8,078 |
| Dependency links between topics | 3,232 |
| Misconceptions (catalog of known wrong ideas) | 6,327 |

Every topic is aligned to US standards: Common Core (CCSSM), Texas (TEKS) and Florida (B.E.S.T.).
Grades run from K to 8 plus high school (`HS`, including Precalculus, Calculus/AP and Personal Financial Literacy).

## Files

| File | What it holds |
|---|---|
| `topics/<topic-id>.json` | One topic: title, strand, grade, stage goals, standards, the topics it requires, and its ordered sub-goals |
| `topics.csv` | Index of all topics (id, title, strand, grade, number of sub-goals, number of required topics) |
| `dependencies.json`, `dependencies.csv` | The prerequisite graph as an edge list: `from` topic → `to` topic |
| `misconceptions.json`, `misconceptions.csv` | The misconception catalog: id, name, description, and the sub-goals that use it |

## A topic

Each topic has **three stages**: 1 = understand the idea, 2 = perform it accurately, 3 = use and explain it.
Its **sub-goals** are ordered steps; each adds exactly one new element.

```json
{
  "id": "rate-two-quantities",
  "stage": 1,
  "order": 1,
  "title": "Describe a rate situation as a ratio of two labeled quantities",
  "new_element": "a ratio whose two terms are measured quantities, each number keeping its own unit",
  "cases": "Whole numbers 1-100 in short verbal situations ... No calculator.",
  "prior": [{ "skill": "...", "topic": "primary.ratios....", "level": "accurate", "role": "component" }],
  "misconceptions": ["mc.ratio...."],
  "standards": ["6.RP.A.2", "..."],
  "scope": "core"
}
```

- `new_element`: the one thing this step adds.
- `cases`: the number ranges, situations and boundaries the step covers (and what it deliberately leaves out).
- `prior`: the earlier skills this step relies on, where they come from, and how well they must be mastered.
- `misconceptions`: ids from `misconceptions.json` that typically show up at this step.
- `scope`: `core`, or a state-specific/enrichment extension.

## Dependencies

`requires` in a topic file (and every row of `dependencies.csv`) says which earlier topic must be mastered, to what
level, before a stage or sub-goal of this topic:

| Field | Values |
|---|---|
| `kind` | `required` (2,583) or `recommended` (615) |
| `level` | `understood` < `accurate` < `fluent` < `automatic`: how far the earlier topic must be mastered |
| `role` | `component` (used directly inside the new skill), `foundation` (the idea it builds on), `transfer` (applied in a new context) |
| `from_stage` / `to_stage` / `to_subgoal` | which stage of the earlier topic, and which stage or sub-goal of this topic needs it |

## Misconceptions

Each entry is a recognizable wrong idea with a stable id (for example
`mc.time.minute-numeral-read-as-minutes`: reading the minute hand on the 3 as "3 minutes"). `used_by` lists the
sub-goals (`topic-id#subgoal-id`) where it is expected. One misconception can appear in several topics.

## Status

This is a draft (catalog version 1.0-draft). The topic map was adapted from a Dutch national curriculum to US
standards and grades; a few topics keep Dutch-origin content that has no US standard, and say so in their text. The
misconception catalog was generated and reviewed with AI assistance; a small share of entries (about 5%) is still
flagged for review. Corrections are welcome as issues or pull requests.

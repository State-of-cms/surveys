# Codebook

## `totals`

| Column | Type | Meaning |
| --- | --- | --- |
| `question_id` | text | The question. See `codebook/questions` |
| `row_id` | text or empty | For grid questions: the statement (`opinions`) or the CMS (`experience`, `chooser`, `happiness`, `architecture`) |
| `option_id` | text | The answer. See `codebook/answers` |
| `n` | integer | How many people answered this question (for a grid: this row) |
| `count` | integer or empty | How many of them gave this answer |
| `percent` | number or empty | `count` / `n` × 100, one decimal |
| `withheld` | true or false | `true`: the count is left out to protect people |

For the row `otherCms`, `n` counts CMSs, not people: one person could add up to 5 other CMSs.

## `totals_by_group`

The columns of `totals`, and:

| Column | Type | Meaning |
| --- | --- | --- |
| `group_by` | text | The question that splits the answers: `role`, `years`, `workplace`, `orgSize`, `sites` or `region` |
| `group_id` | text | The group. Its label is in `codebook/answers` with `kind` = `group` |
| `group_n` | integer | How many people are in the group |

- An answer with no row for a `group_by` had no count that could be shown.
- Grids per CMS, and the questions `movedFrom`, `movedTo` and `triedCms`, are not split: the groups are too small.

## `codebook/questions`

| Column | Type | Meaning |
| --- | --- | --- |
| `question_id` | text | Stable id. It stays the same in later years |
| `number` | text or empty | The number in the 2026 form |
| `section` | text | The step in the form |
| `type` | text | `single`, `multi`, `matrix` (grid), `scale` (1 to 5) or `longtext` |
| `question`, `help` | text | The text people saw. "This CMS" stands for the name of each CMS |
| `max_answers` | integer or empty | The limit, when there was one |
| `asked_if` | text or empty | An extra condition inside a section. Sections also have routes: for example, only people who switched CMS saw the questions about the switch |
| `published` | true or false | `false`: typed text, not in this data |

## `codebook/answers`

| Column | Type | Meaning |
| --- | --- | --- |
| `question_id` | text | The question |
| `kind` | text | `option` (an answer), `row` (a grid row) or `group` (a group in `totals_by_group`) |
| `id`, `label` | text | The id in the data, and its text |

## `codebook/cms`

| Column | Type | Meaning |
| --- | --- | --- |
| `cms_id`, `name` | text | The id in the data, and the name |
| `type` | text or empty | Traditional, Headless, Git-based or Site builder, as set by the survey |

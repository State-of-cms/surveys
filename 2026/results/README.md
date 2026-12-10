# State of CMS 2026: open data

The totals of the [State of CMS 2026](https://stateofcms.com) survey, as CSV and JSON.

- **Answers:** 291 people, 2 November to 2 December 2026.
- **Who runs it:** Bernt Roalkvam, who also develops Splitleaf, a CMS. No vendor paid for the survey or had a say in it.
- **License:** [CC BY 4.0](../../LICENSE). Use the data for any purpose, also commercially. Give credit to State of CMS.

## Files

Each file exists as `.csv` and `.json` with the same rows. All files are UTF-8. An empty CSV cell is `null` in JSON.

| File | One row is |
| --- | --- |
| `totals` | One answer to one question, for all 291 people |
| `totals_by_group` | The same, split by role, years of experience, workplace, company size, number of websites or region |
| `codebook/questions` | A question, with its text, type and who saw it |
| `codebook/answers` | The label of each answer, row and group id |
| `codebook/cms` | A CMS, with its name and type |

[CODEBOOK.md](CODEBOOK.md) explains each column. The full text of each question and its answers is in [questions](../questions/questions.md).

## Read this before you use the numbers

- **The sample is not the market.** Anyone could answer. 68% are developers, 68% have more than 10 years of experience and 59% live in Europe. Only 12 people are content editors or marketers.
- **Totals only.** The survey promised to publish results as totals, so there is no file with one row per person.
- **Percentages use the people who answered that question** (`n`), not all 291. Many questions were shown only to some people.
- **Small numbers move a lot.** With `n` = 30, one person is 3 percentage points.
- **Multiple choice adds up to more than 100%.**

## How the data was made anonymous

The survey did not ask for a name or an account. Emails are stored apart from the answers, with no link, and were never part of this work.

1. **Only totals.** No row describes one person.
2. **No typed text.** Comments and "Other" texts are left out, because people can describe themselves in them.
3. **No times or ids** from the database.
4. **Wider groups.** Small roles, regions and sizes are joined in `totals_by_group`.
5. **Small counts are withheld.** In `totals_by_group`, a count from 1 to 4 is empty and `withheld` is `true`. So are all counts of a group with fewer than 10 answers to the question. Some larger counts are withheld too, so that nobody can subtract their way to a small one.
6. **CMS ratings need 5 answers.** With fewer, the answers about that CMS are withheld in `totals`.

## How the data was cleaned

- Only answers that passed the bot check are included. Three answers with no bot check result are left out.
- A typed name of a listed answer counts as that answer: "Wordpress" is `wordpress`, "11ty" is `eleventy`. This changed 23 typed texts from a small number of people.
- Any other CMS people typed in counts as `otherCms` ("Other CMS"), like any other answer. The names are not published.
- No answers were weighted, guessed or filled in.

## Cite

State of CMS 2026, stateofcms.com. 291 answers, November to December 2026.

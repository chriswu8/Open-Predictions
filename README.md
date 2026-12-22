# Open Predictions

Open Predictions is a research project documenting public predictions about the future, including their authors, timelines, contexts, and assumptions. It is a linked knowledge base, designed so that a prediction can be revisited and evaluated years after it was made.

## Objectives

- Record public predictions accurately, with sources that can be checked.
- Evaluate them against what actually happened.
- Identify whose predictions hold up, which models best explain the world, and under what circumstances they work.
- Understand how human decisions, societal forces, and external events shape outcomes.

## Structure

| Folder | Purpose |
| --- | --- |
| [01 - People & Sources](01%20-%20People%20&%20Sources/) | Who made the predictions, and the videos, podcasts, books, articles, and transcripts they come from. |
| [02 - Predictions](02%20-%20Predictions/) | One record per prediction, filed by subject. |
| [03 - Models & Frameworks](03%20-%20Models%20&%20Frameworks/) | The theories, mechanisms, and assumptions behind predictions, and how models compare. |
| [04 - Outcomes & Evaluation](04%20-%20Outcomes%20&%20Evaluation/) | What happened, how each prediction fared, track records, and why predictions failed. |
| [05 - Synthesis & Insights](05%20-%20Synthesis%20&%20Insights/) | Patterns, trends, and lessons drawn from across the records. |

## How records relate

```text
Person -> Source -> Prediction -> Outcome -> Evaluation -> Synthesis
                        ^                        |
                        |                        v
                      Model <----- evidence for or against
```

A person makes a prediction in a source. A model explains the reasoning behind it. An evaluation compares the prediction with observed outcomes, which adds to the person's track record and to the evidence about the model.

The prediction record is the hub: it links to its person, source, and models, and later to its outcomes and evaluation.

## Principles

1. **Preserve original statements.** Quote the original wording, and keep interpretation in a separate section.
2. **Separate people, predictions, and models.** A prediction states an expected outcome; a model explains why it is expected. Each gets its own record.
3. **Preserve context.** Record dates, expected timelines, circumstances, assumptions, and supporting arguments.
4. **Track outcomes.** Every prediction should eventually link to observed events and an evaluation.
5. **Store once, link elsewhere.** Keep information in one place and reference it with relative links.
6. **Never rewrite history.** Do not alter an original prediction after the fact. Record later revisions separately, with their own date and source.

## Record contents

| Record | Include |
| --- | --- |
| Person | Background, areas of focus, and links to sources and predictions |
| Source | Title, creator, publication date, URL, and links to any transcript |
| Prediction | Exact quote, person, source URL, publication date, timestamp or page, expected timeline, context, assumptions, supporting arguments, interpretation, related models, and status |
| Model | Core claims, mechanisms, assumptions, conditions where it applies, and related predictions |
| Evaluation | Link to the prediction, evaluation date, observed evidence, judgment with reasoning, and remaining uncertainty |

Mark unknown details as unknown rather than guessing.

## Naming

Write research documents in Markdown, and use `YYYY-MM-DD` dates.

| Record | Example |
| --- | --- |
| Person | `Example Person.md` |
| Prediction | `2026-12-22 - Predicted Event.md` (date the prediction was made public) |
| Model | `Game Theory.md` |
| Evaluation | `2028-01-15 - Prediction Evaluation.md` (date of the evaluation) |

Replace "Predicted Event" and "Prediction" with a short, specific title. Avoid characters that Windows does not allow in file names: `< > : " / \ | ? *`.

## Using and maintaining the knowledge base

**Finding things:** start from a person to see their predictions, from a subject folder in `02 - Predictions` to browse by topic, or from a model to see where it has been applied.

**Adding a prediction:**

1. Add or find the person and source in `01 - People & Sources`.
2. Create the prediction record in the best-fitting subject folder. If it spans subjects, file it once and link to it.
3. Link the relevant models, creating profiles where needed.
4. When the timeline passes, record the outcome and evaluation in `04 - Outcomes & Evaluation`, then link them from the prediction.

**Linking:** use relative paths with forward slashes, and write spaces as `%20`. For example, from a record in a `02 - Predictions` subject folder:

```markdown
[Example Person](../../01%20-%20People%20&%20Sources/People/Example%20Person.md)
```

**Moving or renaming files:** update the links that point to them in the same commit.

**Commits:** begin every message with a past-tense verb, such as `Added`, `Documented`, or `Revised`.

The empty `.gitkeep` files exist only because Git does not track empty folders. Delete one once its folder has content.

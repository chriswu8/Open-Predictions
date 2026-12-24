# Open Predictions

Open Predictions is a research project documenting public predictions about the future, including their authors, timelines, contexts, and assumptions. It helps show whose predictions hold up, which models best explain the world, and under what circumstances they work.

## Find a prediction

Open [Predictions](Predictions/), then the person's folder. Files are named by date, so they sort in order.

```text
People/
  Example Person.md
Predictions/
  Example Person/
    2026-12-22 - Short label.md
Evaluations/
  2028-01-15 - Example Person - Short label.md
```

| Folder | Contents |
| --- | --- |
| [People](People/) | One profile per person: background, sources (videos, podcasts, books, articles), and track record. |
| [Predictions](Predictions/) | One folder per person, with one file per prediction. |
| [Evaluations](Evaluations/) | One file per check of a prediction against what happened. |

To find predictions by topic, search the files for `Topic:`.

Notes on a model or theory go in a flat `Models/` folder, one file per model. Create it when the first note is written.

## Add a prediction

1. Create the person's profile in `People/` if there isn't one, and list the source there.
2. Add a file in `Predictions/<Person>/`, dated by when the prediction was made public. Start it with this header:

   ```markdown
   - Person: [Example Person](../../People/Example%20Person.md)
   - Topic:
   - Made public: YYYY-MM-DD
   - Expected by:
   - Source: title, URL, and timestamp or page
   - Model:
   - Status: open
   ```

3. Below the header, add the exact quote, then the context, assumptions, and supporting arguments, then your interpretation in its own section.
4. When the prediction can be checked, add a file in `Evaluations/`, dated by when you checked it. Include the evidence, your judgment, and any remaining uncertainty. Link the two files and update the status. Use `correct`, `partly correct`, or `wrong`.

If a full transcript is worth keeping, save it next to the profile as `People/Example Person - YYYY-MM-DD - Source title.md`.

## Rules

- **Quote the original wording.** Never replace it with a paraphrase.
- **Never rewrite a prediction later.** Record revisions as new predictions, with their own date and source.
- **Keep people, predictions, and models in separate files.** A prediction says what will happen; a model explains why.
- **Store information once** and link to it. Use relative links, with spaces written as `%20`.
- **Mark unknown details as unknown.** Do not guess.
- **Use Markdown files and `YYYY-MM-DD` dates.** Avoid `< > : " / \ | ? *` in file names.
- **Start every commit message with a past-tense verb**, such as `Added` or `Revised`.

The `.gitkeep` files only keep empty folders in Git. Delete each one once its folder has content.

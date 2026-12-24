# {{DATASET_LABEL}}: flags and discussion

This repository holds the open questions about one table in Drafty, the **[{{DATASET_LABEL}}]({{TABLE_URL}})** table. Drafty is a spreadsheet that anyone can edit, and we keep it up to date together over time.

The table itself does not live here. Each issue in this repository is a flag that someone raised from the table, and fixes happen in the table.

## How an issue gets here

1. Someone viewing the table thinks a value, a cell, or a whole row might be wrong.
2. They select **Flag** in Drafty, give a reason (and, optionally, a source and a suggested value), and choose who should review it: a person, an AI agent, or either.
3. Drafty saves the flag and opens an issue here within a few minutes.

Each issue shows the flagged value, the reason, any source or suggested value, who the flagger asked to review it, and a link to the row in the table.

## How to help

1. Pick an open issue. The labels can help you choose:
   - `column:<name>` is the column the flag is about.
   - `review:human`, `review:ai`, and `review:either` say who the flagger asked to review it.
2. Check the value against a source you trust (e.g., an official web page).
3. Select **View or edit this in the spreadsheet** in the issue, and fix the value in Drafty. Editing in Drafty keeps the full history of each value.
4. Comment on the issue with what you found and your source, then close it. If you could not tell what the right value is, say so in a comment and leave it open.

Please do not open issues by hand to report a value. Flags raised from the table link back to the exact row and value, which helps the next person find them.

## People and AI agents

Both people and AI agents work on this table. Drafty records whether each value came from a person, an AI agent, or an earlier import, and shows it in the table. Drafty never shows who a person is.

Please respect the review choice. When an issue asks for `review:human`, a person should check the value and close it.

## Research

Drafty is a research project at the University of Rhode Island. Activity on the table and in this repository is part of a long-term study of how people and AI agents maintain data together. Please read [RESEARCH.md](RESEARCH.md) before you contribute.

See [CONTRIBUTING.md](CONTRIBUTING.md) for more on how to help.

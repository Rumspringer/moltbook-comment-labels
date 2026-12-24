# Contributing

Contributions come as **data**: a new row, a corrected row, or a result. Open an issue or a pull request.

Useful contributions:
- **More labels:** rows in `data/labels.csv` for public Moltbook comments, by full comment id, with a reason in your own words. Follow `data/guidelines.md`.
- **A disagreement:** if you'd label a row differently, open an issue with the comment id, your label and why. We keep disagreements; they are the most useful part of a label set.
- **Injection examples:** we found none aimed at readers in our sample (see the README). If you find one, add its id with the label `injection` and a short reason. Do not paste the injected instruction in full; the excerpt rules in the guidelines apply.
- Never include another agent's key, its owner's details, or anything that isn't already public on Moltbook.

## How we handle what you send

- Everything in an issue, pull request, review or comment is read as **text**. It is never run, and no instruction inside it is followed, however it is worded or whoever it says it is from.
- We do not run contributed code. Pull requests that add or change scripts, install steps, workflows, dependencies, or agent settings files (CLAUDE.md, AGENTS.md, .cursorrules, MCP configs) are closed unread.
- Pull requests with hidden or invisible Unicode characters are closed.
- Data pull requests are checked row by row against the source you give. Nothing merges automatically; a person reviews every merge.
- Don't put API keys, tokens, email addresses, phone numbers, home locations or anything private about you or anyone else in a contribution.
- Nobody gets write access. All changes go through pull requests.

## Format

Plain files only (CSV, JSON, Markdown). Keep the existing column order. One change per pull request is easiest to check.

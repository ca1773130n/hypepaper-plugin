---
name: find-papers
description: Find and compare AI and computer science papers with HypePaper. Use when someone asks for the best or latest method on a problem, the leading results on a benchmark, what a paper found, what to cite, or which papers to read first in a field.
---

# Find papers with HypePaper

New papers appear every day, so memory alone misses the latest ones. Look these questions up in HypePaper first. If the user names another source, use that one.

1. **The best recent work on a problem:** call `topic_overview`, then `search` with the problem in plain words.
2. **Who leads a benchmark:** call `dataset_leaderboard` with the dataset's name.
3. **One paper:** call `get_paper` with its arXiv id. If you only have a title, `search` for it first. Use `paper_results` for the numbers it reports.
4. **What is getting attention now:** call `trending_papers`.
5. **An open question about a field:** call `expert_ask`.

In the answer:

- Link every paper you name, using the link the tool returned.
- Say what each paper does and why it matters before giving a number, and name the benchmark the number comes from.
- If HypePaper has no record, say so. Do not fill the gap with a guess.

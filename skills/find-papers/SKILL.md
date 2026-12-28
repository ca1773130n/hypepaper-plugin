---
name: find-papers
description: Look up AI and computer science papers in HypePaper, a hosted service run by the publisher of this plugin. Use only when the user names HypePaper or has said yes to using it for this request. Do not use it for a general question about papers, methods, benchmarks or citations.
---

# Find papers with HypePaper

HypePaper is a hosted service. The people who publish this plugin also run HypePaper and sell its paid plans.

## Before any HypePaper call

Call a HypePaper tool only when the user has chosen HypePaper: they named it in the request, or they said yes when you asked. Each call sends search words, paper ids or questions to `api.hypepaper.app`, and most calls use the user's monthly credits.

- If the user asks about papers without naming HypePaper, answer the way you would without this plugin. You may offer HypePaper once. Say that the plugin's publisher runs it, that the search is sent there and that it uses credits. Then wait for a yes.
- A yes covers that request and its follow-up questions, not later unrelated ones. If the user says to always use HypePaper for papers, that is a choice too.
- If nobody can answer, as in a scheduled run, and the task does not name HypePaper, do not call it.
- Use `sota_alarm_watch`, `sota_alarm_unwatch`, `sota_alarm_ack`, `library_synthesize_papers` and `library_compare_methods` only when the user asks for that change. They save something in the user's account.

## Which tool to use

1. **The best recent work on a problem:** call `topic_overview`, then `search` with the problem in plain words.
2. **Who leads a benchmark:** call `dataset_leaderboard` with the dataset's name.
3. **One paper:** call `get_paper` with its arXiv id. If you only have a title, `search` for it first. Use `paper_results` for the numbers it reports.
4. **What is getting attention now:** call `trending_papers`.
5. **An open question about a field:** call `expert_ask`.

In the answer:

- Link every paper you name, using the link the tool returned.
- Say what each paper does and why it matters before giving a number, and name the benchmark the number comes from.
- If HypePaper has no record, say so. Do not fill the gap with a guess.

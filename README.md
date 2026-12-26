# HypePaper

Ask your AI for the strongest recent papers on your problem and get answers with a link to every source.

New papers in AI and computer science appear every day, and an assistant working from memory misses the latest ones. HypePaper reads them daily and keeps, for each research topic, what leads and why. This plugin connects your assistant to it.

## Install

Claude Code:

```
/plugin marketplace add ca1773130n/hypepaper-plugin
/plugin install hypepaper@hypepaper
```

Gemini CLI:

```
gemini extensions install https://github.com/ca1773130n/hypepaper-plugin
```

Hermes Agent:

```
hermes plugins install https://github.com/ca1773130n/hypepaper-plugin
```

The first time it is used, your browser opens so you can sign in to HypePaper. A free account works.

## Try asking

- What are the strongest recent papers on 3D Gaussian splatting?
- Which methods lead on COCO object detection?
- What did arXiv 1706.03762 propose, and why did it matter?

## What it sends

Your assistant sends HypePaper the search words, paper ids and questions it needs for your request. Nothing runs on your computer: the plugin is one connection to `api.hypepaper.app` and one short instruction file that tells your assistant when to use it. Most tools only read. Three of them (`sota_alarm_watch`, `sota_alarm_unwatch`, `sota_alarm_ack`) change the benchmark watches in your HypePaper account. Most tool calls use your account's monthly credits. See the [privacy policy](https://hypepaper.app/privacy) and [terms](https://hypepaper.app/terms).

Setup guide: https://hypepaper.app/docs/mcp. Questions: support@hypepaper.app

# HypePaper

Ask your AI for the strongest recent papers on your problem and get answers with a link to every source.

New papers in AI and computer science appear every day, and an assistant working from memory misses the latest ones. HypePaper reads them daily and keeps, for each research topic, what leads and why. This plugin connects your assistant to it.

**Who runs it:** the publisher of this plugin also operates HypePaper, the hosted service it connects to, and sells its paid plans.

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

Antigravity:

```
agy plugin install https://github.com/ca1773130n/hypepaper-plugin
```

Hermes Agent:

```
hermes plugins install https://github.com/ca1773130n/hypepaper-plugin --ref 436ea3c667bf73b0d8182267048e9cd4ec39c6f1
```

In Hermes, name HypePaper in your question. The skill in that version asks you before it sends a search or spends credits.

OpenClaw:

```
openclaw mcp set hypepaper '{"url":"https://api.hypepaper.app/api/v1/mcp/oauth","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login hypepaper
```

Codex:

```
npx skills add ca1773130n/hypepaper-plugin
codex mcp add hypepaper --url https://api.hypepaper.app/api/v1/mcp/oauth
codex mcp login hypepaper
```

OpenCode:

```
npx skills add ca1773130n/hypepaper-plugin
opencode mcp add hypepaper --url https://api.hypepaper.app/api/v1/mcp/oauth
opencode mcp auth hypepaper
```

Any other assistant that reads skills: run `npx skills add ca1773130n/hypepaper-plugin`, then add `https://api.hypepaper.app/api/v1/mcp/oauth` as a remote MCP server that signs in with OAuth.

Cursor: clone the repository into your local plugins folder, then restart Cursor:

```
git clone https://github.com/ca1773130n/hypepaper-plugin ~/.cursor/plugins/local/hypepaper
```

Kiro: open the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL** (older versions: **Import power from GitHub**), and paste:

```
https://github.com/ca1773130n/hypepaper-plugin
```

The first time it is used, your browser opens so you can sign in to HypePaper. A free account works.

## Try asking

- What are the strongest recent papers on 3D Gaussian splatting?
- Which methods lead on COCO object detection?
- What did arXiv 1706.03762 propose, and why did it matter?

## Read without installing

- [AI agents](https://hypepaper.app/fields/agents): the methods that lead this field right now, updated as new papers come in.
- [Can you use a paper's code in your product?](https://blog.hypepaper.app/articles/paper-code-licence-guide) What the common licences allow, for the code and for the model weights.

## What it sends

Your assistant sends HypePaper the search words, paper ids and questions it needs for your request. Nothing runs on your computer: the plugin is one connection to `api.hypepaper.app` and one short instruction file that tells your assistant when to use it. Most tools only read. Five save something in your HypePaper account: `sota_alarm_watch`, `sota_alarm_unwatch` and `sota_alarm_ack` change your benchmark watches, and `library_synthesize_papers` and `library_compare_methods` save a note in your library.

Most tool calls use your account's monthly credits. Every tool works on the free plan, which has 100 credits a month; paid plans have more. Answers written by HypePaper's AI cost extra credits.

See the [privacy policy](https://hypepaper.app/privacy) and [terms](https://hypepaper.app/terms).

Setup guide: https://hypepaper.app/docs/mcp. Questions: support@hypepaper.app

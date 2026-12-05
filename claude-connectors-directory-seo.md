---
layout: default
title: "Claude Connectors Directory: Add an SEO Connector Without Code"
description: "What the Claude connectors directory changes for SEO work, how to add the SpeedyIndex connector in six clicks, and which index and link tasks to hand to Claude."
permalink: /claude-connectors-directory-seo/
image: https://en.speedyindex.com/assets/img/claude-connector/claude-connector-index-check-result.webp
---

# Claude Connectors Directory: Adding an SEO Connector Without Code

![Claude reply after a SpeedyIndex index check: 8 of 10 URLs indexed, 1 not indexed, 1 still checking](https://en.speedyindex.com/assets/img/claude-connector/claude-connector-index-check-result.webp)

The Claude connectors directory is a list of services you can attach to Claude from the chat window: open Plugins, search, click Connect. SpeedyIndex is now one of the connectors in the [Claude connectors directory](https://claude.ai/directory/connectors/speedyindex), so index checks, indexing tasks, backlink checks and Rank Tracker reports can start from a plain sentence. The full walkthrough with a 46-second demo is on the [SpeedyIndex connector page for Claude](https://en.speedyindex.com/claude-connector/?utm_source=github-pages&utm_medium=referral&utm_campaign=claude_directory_dec26).

This note covers three things: how a directory connector differs from a custom MCP server, the six clicks to add it, and which routine SEO jobs are worth moving into a chat.

## Directory connector or custom MCP server?

Both run on the Model Context Protocol. The difference is who does the setup.

| | Directory connector | Custom connector / MCP config |
|---|---|---|
| Where you add it | Claude → Plugins → search | Settings, a config file or a CLI command |
| What you need | A Claude account and a SpeedyIndex API key | The server URL, and for local setups a terminal |
| Who it suits | SEO specialists, content teams, site owners | Developers using Claude Code, Cursor or VS Code |

If you already work in Claude Code or Cursor, the configs are in our earlier note on [running SEO checks through MCP servers in Claude](/claude-seo/). If you only use Claude in the browser or the desktop app, the directory route below is enough.

## Six clicks to connect

1. In Claude, click **+** in the message box, then **Plugins**.
2. Choose **Add or manage plugins**.
3. Search for **SpeedyIndex** and open the connector.
4. Click **Connect**.
5. Paste your API key from the SpeedyIndex dashboard (API section) and click **Connect**.
6. Claude shows **Connected to SpeedyIndex**.

![Step 3: searching for SpeedyIndex in Claude's plugin list](https://en.speedyindex.com/assets/img/claude-connector/claude-connector-step-3.webp)

The first time Claude calls a SpeedyIndex tool, it asks for permission: **Allow once** or **Always allow**. A sensible split is "Always allow" for read-only tools (balance, task reports) and "Allow once" for anything that starts a paid task.

## Four jobs worth moving into the chat

**Index checks.** "Check if these 10 URLs are indexed in Google." One task takes up to 10,000 URLs and can run against Google, Yandex or Bing. It's the same engine as the [bulk Google index checker](https://en.speedyindex.com/google-index-checker/) on the site; Claude just creates the task and reads the report back. In our demo the reply was 8 indexed, 1 not indexed and 1 still checking, so expect some URLs to finish later. Ask for the report again; reading it costs nothing.

**Indexing the misses.** "Send the pages that aren't indexed for Google indexing." The not-indexed list is already in the conversation, so there's no spreadsheet step. Google indexing is pay-per-indexed: URLs not indexed by the check on day 7 are refunded automatically.

**Backlink checks.** "Are my backlinks on these pages still live and dofollow?" You get the HTTP status, anchor, nofollow flag, Moz DA and spam score for each donor page.

**Rankings.** "How did my keywords move in Google this week?" Claude reads your Rank Tracker projects, including whether your site is cited in the AI Overview for a query.

## Costs and limits

- The connector is free to add. Tasks spend tokens from your SpeedyIndex balance; new accounts get 100 free tokens.
- Your Claude plan is billed separately. The demo was recorded on a Claude Free account.
- The connector can't pay, create invoices, or delete projects and tasks.
- Rank answers come only from Rank Tracker projects you've already set up.

## A short routine to try

Paste a list of pages you published last week and ask Claude to check them in Google. Ask it to show the not-indexed URLs before submitting anything. Approve the indexing task once, then come back in a few days and ask for the report. The whole loop stays in one thread, which makes it easy to see what was sent and when.

---

*Claude is a trademark of Anthropic. SpeedyIndex is an independent service listed in the Claude connectors directory; it is not affiliated with or endorsed by Anthropic.*

---
title: "Competitive Analysis privacy"
description: "What the Competitive Analysis plugin and its server collect, keep and share."
---

# Competitive Analysis: Privacy Policy

_Last updated: December 29, 2026_

Competitive Analysis is a plugin for ChatGPT, Codex and Claude, published by [Aaron Roy](https://aaronroy.com/about/).

It has two parts: written instructions the model follows, and a small server that looks up public records about companies. The instructions collect nothing, so this page is mostly about the server.

## What the server receives

When a teardown calls one of the plugin's four tools, the server gets only what that tool needs: a page address on the company's website, the company's or product's name, its domain and US state, or the ids of job postings from an earlier answer, along with options such as a date range. It never receives your prompts, the rest of the conversation, the report, your name or your account. If the app attaches its own details to a call, the server uses none of them and keeps none.

The tools are built for companies and don't look people up. Their answers leave out the people named in SEC filings and the usernames on Hacker News. If someone types a person's name where a company name goes, the server treats it like any other input: it uses it for that one lookup and caches the public result as described below.

## What it does with it

It looks the company up in public sources and sends back dated evidence: the company's public job board on Greenhouse, Lever or Ashby, plus a few careers pages on the company's own domain to find that board; Hacker News search (hn.algolia.com); and SEC EDGAR. Those sites see the page address, name or domain in a request from the server, with a user agent that names the plugin and my email address (EDGAR asks for one).

All of those are free. Page history isn't: the server no longer reads the Wayback Machine, and asks [Exa](https://exa.ai), a search API, for the page's title and headings as Exa had them stored by up to four dates: today and the first of the months three, five and seven back. Exa gets the page address and those dates under my account, which I pay for, and nothing about you. The server asks Exa at most 300 times a day in all.

## What it keeps

- Cached public answers, stored under the page address, name or domain asked about, so the same question doesn't hit a source twice: Exa's stored titles and headings for up to 30 days, SEC filings for a day, Hacker News search results for six hours, job boards for an hour. Archived page readings the server cached before December 29, 2026 stay until they expire, up to a year after they were read.
- A daily count of calls per tool, split by outcome, such as ok or busy. The counts hold no inputs, network addresses or identifiers, so they can't be tied to a company or a person. I keep them for 90 days, and a weekly total goes to a private Discord channel I use for alerts.
- No request logs of my own. Logging is off on the server.

## Who else is involved

- Cloudflare hosts the server. Like any host, it sees the network address each request comes from, to route it and to slow down floods; I don't record those addresses. In ChatGPT and claude.ai, calls come from OpenAI's and Anthropic's servers; in an app that runs on your computer, such as Claude Code, they come from your computer. [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/) covers what it handles.
- Exa answers the page history lookups. It sees the server's requests, never yours: a page address and a date. [Exa's privacy policy](https://exa.ai/privacy-policy) covers what it handles.
- OpenAI or Anthropic, as with any conversation, under [OpenAI's privacy policy](https://openai.com/policies/privacy-policy/) or [Anthropic's](https://www.anthropic.com/legal/privacy).
- The public websites the model reads with its own browsing, including the company's site, the Internet Archive and public job boards.
- Any research plugin you connect yourself, such as Clay, under that vendor's terms. With Clay, that's the company's name and domain, never a person's. The plugin never asks you for a key and never stores one.

## Your choices

There's no account and nothing tied to you, so there's nothing of yours for me to look up or delete. To stop using the server, disconnect or uninstall the plugin; the method still works from the model's own browsing. Questions: [aaron@aaronroy.com](mailto:aaron@aaronroy.com?subject=Competitive%20Analysis%20plugin).
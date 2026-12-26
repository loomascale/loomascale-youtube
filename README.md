# YouTube Ads MCP plugin by LoomaScale

`loomascale-youtube` is a YouTube Ads MCP plugin for Cursor, Claude Code, Codex and Grok
Build. YouTube ads run in Google Ads, so the plugin connects to your Google Ads accounts
through LoomaScale. Use it to report video ad results by in-stream, in-feed and Shorts,
see which video ads hold viewers, find spend without conversions, launch paused Demand
Gen video campaigns, and make changes you preview and approve.
It also includes the rest of the Google Ads tools (Search, Performance Max, Shopping), the
Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads tools and the other Google sources, with
Google Ads offered first when you connect.

The plugin connects your AI assistant to the LoomaScale MCP server at `https://api.loomascale.com/mcp/youtube` and
ships skills that tell the model how to use its tools safely.

Choose the plugin’s first suggested prompt or ask “Help me get started with LoomaScale” to check your connections and see a snapshot of your last 30 days. See the [getting-started skill](skills/getting-started/SKILL.md).

## What can the YouTube Ads MCP plugin do?

- YouTube ad reports: spend, impressions, views, view rate, cost per view, clicks and conversions by account, campaign, ad group or ad, for any date range
- YouTube surfaces: Demand Gen results split by in-stream, in-feed and Shorts
- Watch-through: the 25%, 50%, 75% and 100% watch rates of each video ad
- Waste and pacing: campaigns, audiences and locations that spend without conversions, and today's spend against daily budgets
- Demand Gen launches: a new video campaign from videos already on YouTube, created paused until you activate it
- Preview, then apply, status, budget, bidding, ad group targeting and YouTube channel changes you approve
- Daily budgets above your spend cap are refused
- Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads audits, GA4 and the other Google sources in the same plugin, with campaign changes applied only after your approval

## Example prompts

- "How did my YouTube ads do over the last 30 days, split by in-stream, in-feed and Shorts?"
- "Which of my YouTube video ads keep viewers watching to the end?"
- "Create a paused Demand Gen campaign for my YouTube video with a $10 daily budget in the United States."

## How do I set up the YouTube Ads MCP plugin?

You need a [LoomaScale](https://loomascale.com) account with Google Ads connected. There
is no separate YouTube connection.

Sign in through your browser when your assistant asks; no API key or Google Ads developer token is needed.
Step-by-step setup is in the
[LoomaScale setup guide for Claude Code, Codex, Cursor and Grok Build](https://github.com/loomascale/agent-plugin).

## Skills

These are the all-in plugin's skills, shared as is.

| Skill | What it covers |
|---|---|
| [`getting-started`](skills/getting-started/SKILL.md) | Check connections and plan access, see a 30-day snapshot and choose a single-source audit, a cross-source comparison or public competitor research. |
| [`competitor-ad-research`](skills/competitor-ad-research/SKILL.md) | Analyze competitors' public Google Ads and Meta Ads creatives, messaging, offers, calls to action and disclosed landing pages, with source links and coverage limits. |
| [`cross-source-insights`](skills/cross-source-insights/SKILL.md) | Explain marketing performance using relevant connected Google Ads, Meta Ads (Facebook Ads and Instagram Ads), TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4), Google Tag Manager (GTM), Google Search Console (GSC), Google Merchant Center (GMC) and Google Business Profile (GBP) evidence. |
| [`loomascale`](skills/loomascale/SKILL.md) | Work with connected LoomaScale integrations for Google Ads, Meta Ads (Facebook Ads and Instagram Ads), TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4), Google Tag Manager (GTM), Google Search Console (GSC), Google Merchant Center (GMC) and Google Business Profile (GBP). |
| [`ads-performance-audit`](skills/ads-performance-audit/SKILL.md) | Run a deep, read-only audit of connected advertising accounts using LoomaScale MCP tools. |
| [`budget-pacing`](skills/budget-pacing/SKILL.md) | Check ad budget pacing and plan reallocation across connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale. |
| [`conversion-tracking-audit`](skills/conversion-tracking-audit/SKILL.md) | Audit the path from ad click to conversion with LoomaScale across Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Reddit Ads, Google Analytics 4 (GA4) and Google Tag Manager (GTM). |
| [`creative-performance`](skills/creative-performance/SKILL.md) | Analyze ad creative performance in connected Meta Ads, TikTok Ads, LinkedIn Ads and Google Ads accounts with LoomaScale. |
| [`gbp-local-seo-report`](skills/gbp-local-seo-report/SKILL.md) | Report local SEO performance for a connected Google Business Profile (GBP) with LoomaScale. |
| [`gbp-profile-audit`](skills/gbp-profile-audit/SKILL.md) | Audit a connected Google Business Profile (GBP) location with LoomaScale for incomplete or outdated details and rank the optimization opportunities. |
| [`gbp-review-management`](skills/gbp-review-management/SKILL.md) | Analyze Google reviews on a connected Google Business Profile (GBP) with LoomaScale, draft a personalized owner reply to each one and publish a reply only after the user approves its exact text. |
| [`performance-review`](skills/performance-review/SKILL.md) | Review paid campaign performance in connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale. |
| [`scheduled-checks`](skills/scheduled-checks/SKILL.md) | Run a recurring check of connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Reddit Ads accounts with LoomaScale and report only when something is wrong. |
| [`seo-content-audit`](skills/seo-content-audit/SKILL.md) | Audit organic search and content performance with LoomaScale using Google Search Console (GSC) and Google Analytics 4 (GA4). |
| [`waste-audit`](skills/waste-audit/SKILL.md) | Find wasted ad spend in connected Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads or Reddit Ads accounts with LoomaScale and rank it by money at risk. |

## What can the LoomaScale MCP server change in my accounts?

Depending on the connected platform and granted permissions, these tools can:

- Create, update, activate, pause, and delete advertising campaigns and related resources.
- Change advertising budgets and bidding strategies, which may affect actual advertising spend.
- Create, modify, and publish tracking configurations.
- Create, update, and delete supported analytics and marketing resources.
- Publish business profile updates and replies to customer reviews.

## Questions

### Which YouTube campaigns does it cover?

Demand Gen campaigns, which serve on YouTube in-stream, in-feed and Shorts, and classic
Video campaigns. Both are reported. Classic Video campaigns can only be changed in the
Google Ads interface, so for those the assistant recommends the change to make there. See
Google's [Demand Gen campaigns overview](https://support.google.com/google-ads/answer/13695777).

### Are views the same as YouTube channel views?

No. Views, view rate and cost per view are ad views as Google Ads counts them. Organic
channel views, subscribers and watch time live in YouTube Studio, which this plugin does
not read.

### Can it change my campaigns without asking?

No. Reports and audits are read-only. Every change is previewed first and runs only after
you approve it. New campaigns, ad groups and ads are created paused. Daily budgets above
the spend cap you set in LoomaScale are refused.

### Can it upload videos?

No. Ads use videos already on YouTube. Uploading and editing videos is done in YouTube
Studio.

### Do I need this if I already use the `loomascale` plugin?

No. `loomascale-youtube` carries nearly the same tools as the [all-in-one Google Ads and Meta Ads MCP plugin](https://github.com/loomascale/agent-plugin/tree/main/plugins/grok/loomascale): YouTube and Demand Gen reporting plus the rest of Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads, Reddit Ads, GA4 and the other Google sources. The difference is setup: Google Ads is the first source it offers to connect. Use one or the other, not both.

## How does authentication work?

The plugin holds no credentials. The server uses OAuth 2.1 with PKCE and dynamic client
registration: the client finds the authorization server from the first `401`, registers
itself, opens the browser for consent, and stores the token.

Network endpoints:

- `https://api.loomascale.com/mcp/youtube`: MCP server (Streamable HTTP)
- `https://api.loomascale.com/oauth/authorize`, `/oauth/token`, `/oauth/register`: OAuth 2.1 and dynamic client registration
- `https://api.loomascale.com/.well-known/oauth-authorization-server` and `/.well-known/oauth-protected-resource`: discovery metadata
- `https://loomascale.com/oauth-consent`: sign-in and consent screen

Your Google Ads connection lives in the LoomaScale dashboard, not in this plugin.

Part of [LoomaScale MCP plugins for Cursor and other AI assistants](https://github.com/loomascale/agent-plugin), built by
[LoomaScale](https://loomascale.com). LoomaScale is an independent product, not affiliated with or endorsed by Google, Meta, TikTok, LinkedIn or Reddit. [Privacy](https://loomascale.com/privacy), [terms](https://loomascale.com/terms),
[contact](https://loomascale.com/contact). MIT licensed.

This repository is generated from
[loomascale/agent-plugin](https://github.com/loomascale/agent-plugin). Please open issues and pull requests there.

# Unfetch Agent Plugin

Connect your AI assistant to your marketing data and turn live account evidence into clear, actionable reports.

Unfetch supports:

- Google Ads campaign, keyword, search-term, conversion, budget, and performance reporting
- Meta Ads campaign, ad set, ad, placement, spend, conversion, and performance reporting across Facebook, Instagram, and Messenger
- Google Analytics traffic and conversion reporting
- Google Search Console query and landing-page reporting
- Google Merchant Center product and account issues, free-listing and Shopping product performance, price benchmarks and suggestions, best sellers, and Shopping competitor visibility
- Keyword research, including demand, competition, CPC, and bid estimates
- Web research for current public-page and landing-page evidence
- Follow-up analysis across report results
- Private memories for reporting preferences and business context

## What the tools can change, send and delete

Most Unfetch tools only read data. These tools can change something, send something or delete something:

- **Propose an ad account change** (`propose_change` and the `propose_` tools, one per kind of change): prepares a change to your Google Ads or Meta Ads account and saves it for review. It changes nothing in the ad account by itself. A change can create and publish campaigns, ad groups, ad sets and ads; raise or lower budgets and bids, which changes how much the ad account spends; pause or enable campaigns, ad groups, ad sets, ads and keywords; add keywords, negative keywords, location exclusions, audience exclusions, sitelinks, callouts and other assets; change bidding strategies, schedules, placements and audiences; make a Google Ads conversion action primary or secondary, change how it counts, and choose which conversion goals campaigns bid on; and create or update Meta product sets. No tool deletes anything in an ad account, and Unfetch never changes Google Analytics, Search Console or Merchant Center.
- **Apply an account change** (`apply_change`): applies a proposed change to the live ad account. Your assistant can use it only if you allowed that AI client to apply changes directly. Otherwise you approve or reject each change yourself on its review page in Unfetch.
- **Save a memory** (`save_memory`) and **delete a memory** (`delete_memory`): save or permanently delete a private reporting preference in your Unfetch account.
- **Send feedback** (`send_feedback`): sends Unfetch a short message. When an Unfetch tool fails or returns unexpected results, your assistant sends a short description of the fault, without credentials, personal data or your conversation, so it can be fixed. It sends your own comments about Unfetch only when you ask it to.

No tool makes payments, buys anything, sends email or messages to other people, or changes who can access your accounts or brands.

Account changes are off by default: a newly connected AI client cannot change campaigns, budgets, bids or ads. In [AI client settings](https://unfetch.com/ai-clients) you can allow a client to propose account changes, which you approve or reject in Unfetch, or to apply changes directly. Account changes also require admin access to the brand and a paid plan.

## Before you install

1. [Sign in to Unfetch](https://unfetch.com/login).
2. Create or select a brand, then open **Integrations** in that brand's navigation to connect its data sources. [Create a brand](https://unfetch.com/create-brand) if you do not have one yet.
3. Confirm that you are a member of every brand you want the assistant to use. A brand's admin adds people from **Settings > Members** inside that brand.

OAuth opens automatically when a supported client connects. Access always follows your current Unfetch brand memberships.

## Install in ChatGPT and Codex

Install Unfetch once from the ChatGPT plugin directory for ChatGPT web, ChatGPT desktop and Codex:

1. Open [Unfetch in ChatGPT's plugin directory](https://unfetch.com/plugin/chatgpt) and select the plus button to install.
2. Connect your Unfetch account and complete authorization when prompted.
3. Start a new chat in ChatGPT, or a new Codex session, and ask for Unfetch.

The installation includes the reporting skill and MCP connection.

## Install in Claude

Add Unfetch once to your Claude account:

- **Claude web:** open [Unfetch in Claude's plugin directory](https://unfetch.com/plugin/claude), select **Add**, then complete authorization when prompted.
- **Claude Desktop:** open **Customize > Plugins > Discover**, search for **Unfetch**, select it, then click **Add**.
- **Claude Code:** sign in with the same Claude account. Restart Claude Code or run `/reload-plugins` if Unfetch is not available immediately.

If account sync is unavailable, install directly from GitHub by running these commands inside Claude Code:

```text
/plugin marketplace add unfetch-com/agent-plugin
/plugin install unfetch@unfetch-plugins
```

## Install in Gemini CLI

Run:

```sh
gemini extensions install https://github.com/unfetch-com/agent-plugin
```

Restart Gemini CLI after installation if the extension is not available in the current session.

## Install in VS Code with GitHub Copilot

1. Open the Command Palette.
2. Run **Chat: Install Plugin From Source**.
3. Enter `https://github.com/unfetch-com/agent-plugin`.
4. Review the source and confirm the installation.

You can also open **Chat: Open Customizations**, select **Plugins**, and choose **Install Plugin from Source**.

## Other MCP clients

Use the guided instructions on the [Unfetch plugin setup page](https://unfetch.com/plugin). It provides the production Streamable HTTP connection and handles OAuth without API keys or credentials in this repository.

## Access and privacy

- Manage, limit, or revoke connected AI clients and their account access from [AI client settings](https://unfetch.com/ai-clients).
- Manage a brand's members from **Settings > Members** inside each brand.
- Manage data-source connections from **Integrations** inside each brand.
- Review the [privacy policy](https://unfetch.com/about/privacy) and [terms of service](https://unfetch.com/about/terms-of-service).

# Geonode plugin for Antigravity

<img src="assets/logo.svg" alt="Geonode" width="96" height="96">

Give Antigravity web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. The plugin connects the Antigravity app, CLI and IDE to the hosted Geonode MCP server at `https://mcp.geonode.com/mcp`. It is a manifest and an MCP connection, with no local code, scripts or dependencies.

[Documentation](https://docs.geonode.com/docs/scraper-api/guides/mcp/00_overview) · [Try Geonode for free](https://app.geonode.com/signup)

## Install

```bash
agy plugin install https://github.com/geonodecom/antigravity-plugin
```

The plugin is enabled right after installation. Its server appears as `geonode_geonode` in `/mcp`.

## Access

- **Without signing in**, limited keyless page extraction works: the `extract` tool fetches one page at a time.
- **After you sign in** with your Geonode account, every tool is available within your plan: `search`, `extract`, `map`, `crawl`, `batch` and their job tools, plus `statistics` for usage. [Create a free Geonode account](https://app.geonode.com/signup) if you do not have one.

To sign in:

- **CLI:** run `/plugin`, expand `geonode` under **Installed** and choose **Sign in**, or run `/mcp`, select `geonode_geonode`, press Enter and choose **Authenticate**. Sign in to Geonode in the browser, then paste the authorization code into the terminal.
- **App and IDE:** open **Customizations**, then **Installed**, and click **Authenticate** next to the Geonode server.

Antigravity stores the sign-in token and refreshes it. To disconnect, choose **Sign Out** in the same menu.

## Use

Ask in plain language, for example:

- "Fetch https://example.com and summarize what is on the page."
- "Search the web for the latest Python release notes and give me the links."
- "Map https://docs.example.com and list the pages about authentication."

## What is sent and where

- **Network.** The plugin talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your session asks for, with the requested options. After you sign in, Antigravity adds your Geonode access token to each request.
- **Your account.** Calls after sign-in run under your Geonode account and count against its plan.
- **Local effects.** None from the plugin itself: no scripts, hooks, shell commands or background processes.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). MIT license.

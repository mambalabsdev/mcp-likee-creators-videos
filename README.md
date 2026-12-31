# Likee Creator Profiles and Videos MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-likee-creators-videos/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-likee-creators-videos) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-likee-creators-videos%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-likee-creators-videos&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-likee-creators-videos)](https://www.npmjs.com/package/@mambalabsdev/mcp-likee-creators-videos) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-likee-creators-videos)](https://www.npmjs.com/package/@mambalabsdev/mcp-likee-creators-videos) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-likee-creators-videos)](https://github.com/mambalabsdev/mcp-likee-creators-videos/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-likee-creators-videos) <a href="https://serverdex.io/server/com-mambabuilt-mcp-likee-creators-videos?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Likee Creators Videos: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-likee-creators-videos-15b656d7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-likee-creators-videos-15b656d7)


An MCP server for the Mamba Labs Likee Creator Profiles and Videos actor on Apify. Likee creators, videos, and top creators by country as rows.

![Likee Creator Profiles and Videos output sample](docs/screenshots/likee-creators-videos.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes Likee IDs, likee.video links, or country codes and returns one row per creator with followers, likes, social handles, and likes per follower, with optional public videos per creator and each video's engagement rate, and can list Likee's popular creators for a country.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-likee-creators-videos": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-likee-creators-videos"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `get_likee_creators_videos` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "How many followers and total likes does the Likee creator HouseofB have?"
- "List the 10 newest Likee videos of HouseofB with plays and likes."
- "Who are the top 20 popular Likee creators in Russia right now?"

## Tool

`get_likee_creators_videos`. One tool. Example arguments:

```json
{
  "creators": [
    "HouseofB"
  ],
  "include_videos": true,
  "max_videos_per_creator": 10
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `creators` | array | no | Likee IDs (HouseofB or @HouseofB) or likee.video links (https://likee.video/@HouseofB). Each creator returns one row with followers, total likes, level, verified label, bio, and linked social handles. |
| `popular_countries` | array | no | Optional. 2 letter country codes such as US, RU, PK, or EG. Each code returns Likee's popular creator list for that country, and each creator on it gets a creator row. For a country where Likee keeps no list of its own, Likee answers with its default list. |
| `max_popular_per_country` | number | no | How many creators to keep from each country's popular list, in Likee's order. Default 20, maximum 100. |
| `include_videos` | boolean | no | yes to add one row per public video of each creator, newest first. Default no. |
| `max_videos_per_creator` | number | no | Videos to return per creator, newest first. Default 20, maximum 500. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `creator-row`, one creator | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `video-row`, one video | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `apify-actor-start`, per run start | $0.003 | $0.003 | $0.003 | $0.003 |

Creators that do not exist, removed accounts, popular list summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/likee-creators-videos](https://apify.com/mambalabs/likee-creators-videos)

## License

MIT. See [LICENSE](LICENSE).

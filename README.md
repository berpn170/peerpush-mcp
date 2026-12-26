# peerpush mcp: Setup, 9 Tools, Rate Limits, Pricing, and What You Can Actually Do With It

**peerpush mcp** is a remote MCP server that lets an AI assistant search a software catalog, find alternatives, compare products, check trends and deals, and create a private, unclaimed product listing. The main endpoint needs **no API key and no account**, and connecting to it does **not** require buying a PeerPush launch plan.

The quick setup for Claude Code is:

bash
claude mcp add peerpush --transport http https://peerpush.com/api/mcp


That distinction between **using the MCP server** and **paying to launch a product on PeerPush** matters. The server is a free interface to the catalog. Paid plans buy faster or more prominent product placement; they do not unlock the nine tools.

If you already know you want the catalog behind it, [👉 open PeerPush and explore the products your agent will search](https://peerpush.com/?atp=004xMu). Disclosure: I may earn a commission if you buy a paid service through my links. For simply connecting an AI assistant, use the free MCP endpoint described below rather than buying anything.

## What you can do with peerpush mcp

PeerPush describes the server with this purpose:

> Find and compare software, SaaS, developer, and AI tools: alternatives, pricing, platforms, trends.

Once connected, prompts such as these are within scope:

- “What are the best alternatives to Notion?”
- “Find me a free email API for developers.”
- “Compare Vercel, Netlify, and Railway.”
- “What’s trending in developer tools this week?”
- “Show me free CLI tools for deployment.”
- “Are there active deals on project management tools?”
- “Tell me about Supabase: pricing, platforms, and target audience.”
- “Create a product on PeerPush with these details.”

The useful part is the structured output. A product record can include pricing type and starting price, platforms, use cases, audiences, categories, community ratings, alternatives, active deals, website uptime, and direct links or commands for particular product types.

That last group is especially practical:

- Mobile apps can return `appStoreUrl` and `playStoreUrl`.
- MCP servers can return a connectable `mcpServerUrl`.
- CLI tools can return a one-line `cliInstallCommand`.
- APIs can return `apiDocsUrl`.

An agent can therefore do more than suggest a name. It can hand the user an installation route or documentation link, provided that information exists in the record.

## PeerPush pricing: what buyers pay for, and what stays free

The MCP server itself is free to connect. PeerPush’s paid products concern launching and promoting a listing, plus separate promotional services.

These are the launch options shown on the PeerPush pricing page in December 2026 checks. All paid launch prices are **one-time charges**, not subscriptions.

| Option | Price and billing | What it adds | Where to buy |
| --- | ---: | --- | --- |
| Free submission | $0 | Enters the launch queue. The product is not visible until its launch slot, and PeerPush says the queue can be long. | [ Start with PeerPush’s free submission route](https://peerpush.com/?atp=004xMu) |
| Standard Launch | $45, one time | Publishes immediately, with a permanent link to your website, search-engine indexing, availability to AI assistants, product videos, 10 PeerPush points, and a visibility analytics dashboard. | [ Choose Standard Launch on PeerPush](https://peerpush.com/?atp=004xMu) |
| Launch + 7d Promotion | $99, one time | Standard Launch plus 7 days of featured placement, highlighted feed placement, 20 points, and a vendor-estimated 20,000 impressions. The page displays $129 as the old price. | [ Choose the 7-day launch promotion on PeerPush](https://peerpush.com/?atp=004xMu) |
| Launch + 30d Promotion | $229, one time | Standard Launch plus 30 days of featured placement, highlighted feed placement, 40 points, and a vendor-estimated 100,000 impressions. The page displays $499 as the old price. | [ Choose the 30-day launch promotion on PeerPush](https://peerpush.com/?atp=004xMu) |

The impression numbers are PeerPush’s estimates, not guaranteed traffic. The crossed-out or “was” prices also should not be treated as evidence of what a typical buyer previously paid.

PeerPush’s terms describe payments for paid promotion services as final and non-refundable, with exceptions for directory submissions. Read the checkout terms before paying, particularly if you are buying placement for a product that is not ready to convert visitors.

Separate services are not launch-plan tiers:

- Directory submission packages cover **30, 60, or 100 directories**, priced at **$149, $199, and $249** respectively in the December checks. Estimated delivery is **3–7 business days**, with progress updates, support, and final results inside PeerPush. Listing approval by those directories is not guaranteed.
- Sponsored placement starts at **$129 per week**.
- A newsletter feature is an add-on rather than a standalone launch plan.

My buying advice is uncomplicated. Pay $0 if timing does not matter. The $45 Standard Launch is the sensible paid choice when immediate publication and indexing matter. The $99 and $229 options make sense when you specifically want featured placement and accept that estimated impressions are not sales. None of them is necessary for using **peerpush mcp**.

## Endpoints, limits, and choosing the right one

PeerPush offers three relevant interfaces:

| Interface | Address | Access and limits | Best use |
| --- | --- | --- | --- |
| Full MCP endpoint | `https://peerpush.com/api/mcp` | All 9 tools, including product creation. No key. Up to **60 requests per minute per IP**. | Personal assistants, coding tools, and workflows that may create products |
| Discovery-only MCP endpoint | `https://peerpush.com/api/mcp/discovery` | The 8 read-only discovery tools. No key. Up to **600 requests per minute per IP**. | Hosted assistants calling from shared IP addresses |
| REST API | `https://peerpush.com/api/v1` | **14 endpoints**, free API key, up to **5,000 requests per hour per key**. List responses return up to **50 results per page**. | Backend software, scripts, scheduled jobs, and applications that do not speak MCP |

Both MCP endpoints use **streamable HTTP** and answer stateless JSON-RPC requests. That means a standard MCP client can use them, and a plain HTTP request can also work.

For most readers setting up Claude Code, Cursor, or VS Code, use the main `/api/mcp` endpoint. It is simpler and exposes everything.

Choose `/api/mcp/discovery` when an assistant runs on infrastructure with many users sharing an IP. Its higher request allowance and read-only tool set are a better fit there. A shared IP can still consume the same per-IP allowance across multiple users, so a high limit is not a guarantee against throttling.

Choose REST when you are building a service rather than adding a tool to a conversational assistant. You get explicit HTTP routes, an OpenAPI specification, and a key you can scope or rotate. PeerPush allows up to **10 free API keys per account**. Keys can be sent in the recommended `X-PeerPush-Api-Key` header or as the `api_key` query parameter; the header avoids putting credentials in URLs.

## The 9 MCP tools, without the marketing shorthand

| Tool | What it does | Details worth knowing |
| --- | --- | --- |
| `peerpush_find_alternative` | Finds alternatives and competitors to a named product, ranked by community engagement | Best for “alternative to X” and replacement searches. Pricing and platform arguments can narrow the result. |
| `peerpush_find_product` | Searches by natural-language need, with structured filters | Use this for “find a free email API” rather than a query about one named product. Semantic matching supplements filters. |
| `peerpush_compare` | Compares **2–5** products side by side | Covers pricing, platforms, features, and community metrics. More than five products will not fit one comparison call. |
| `peerpush_product_details` | Returns comprehensive information about one product | Use it after a list search; list tools shorten descriptions to keep responses smaller. |
| `peerpush_trending` | Shows products gaining momentum | Supports day, week, or month periods and can include rising engagement and award-related signals. |
| `peerpush_discover` | Browses by structured criteria rather than a keyword | Filters include use case, audience, platform, pricing model, and category. Useful for controlled catalog browsing. |
| `peerpush_deals` | Lists products with currently active discounts | Returns active discount information and products to link. Still verify a code on the vendor’s own checkout before relying on it. |
| `peerpush_new_launches` | Lists recently launched products | Suitable for “what launched recently?” questions; REST equivalent uses a `days` parameter. |
| `peerpush_create_product` | Creates a private, unclaimed product | Does not publish, claim, or purchase anything. Returns a private claim link that must be handled carefully. |

The first eight are the read-only discovery set. Product creation is the only tool that changes data.

A few filters are precise enough to save an agent from bad recommendations. The platform vocabulary includes `Web`, `Api`, `Desktop`, `Mcp`, `Cli`, `Mobile`, `Ios`, and `Android`. Pricing types include `Free`, `Freemium`, `Subscription`, `OneTime`, and `Paid`. `Free` and `Freemium` are not interchangeable: a free trial or limited free tier should not be presented as a fully free tool.

Sorting options shown in the inspected schema are `score`, `newest`, and `trending`, with `score` as the default. That tool’s `limit` defaults to **10** and ranges from **1 to 20**. If you ask an assistant to apply its own judgment to dozens of candidates, it may need to retrieve and compare them in batches.

Useful platform-specific prompts include:

- `platforms:["Mobile"]` for mobile apps with store links.
- `platforms:["Mcp"]` for MCP servers with connectable endpoints.
- `platforms:["Cli"]` for tools with install commands.

## Adding it to your AI client

### Claude Code

bash
claude mcp add peerpush --transport http https://peerpush.com/api/mcp


The official page also shows this ordering, which performs the same job:

bash
claude mcp add --transport http peerpush https://peerpush.com/api/mcp


### A general MCP client configuration

For clients using an `mcpServers` object:

json
{
  "mcpServers": {
    "peerpush": {
      "url": "https://peerpush.com/api/mcp"
    }
  }
}


### Cursor

Add the following to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` to make it available across projects:

json
{
  "mcpServers": {
    "peerpush": {
      "url": "https://peerpush.com/api/mcp"
    }
  }
}


### VS Code

VS Code uses a `servers` key and explicitly identifies the transport type:

json
{
  "servers": {
    "peerpush": {
      "type": "http",
      "url": "https://peerpush.com/api/mcp"
    }
  }
}


You can also add it from the command line:

bash
code --add-mcp '{"name":"peerpush","type":"http","url":"https://peerpush.com/api/mcp"}'


### Claude Desktop and Claude web

In Claude Desktop, go to **Settings → Connectors → Add custom connector** and enter:

text
https://peerpush.com/api/mcp


PeerPush is also listed as a Claude connector and as a ChatGPT plugin, which gives users of those products an alternative to editing configuration files.

### Codex and opencode

bash
codex mcp add peerpush --url https://peerpush.com/api/mcp


bash
opencode mcp add peerpush --url https://peerpush.com/api/mcp


After connecting, ask a narrow test question before giving the agent a broad research task. “Find three free alternatives to Notion and return their pricing types and websites” is a better test than “find me the best productivity software.” You can immediately see whether the client called the expected tool and whether its answer preserved the filters.

## Calling peerpush mcp without an MCP client

This request finds three free alternatives to Notion through the discovery endpoint:

bash
curl -X POST https://peerpush.com/api/mcp/discovery \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"peerpush_find_alternative","arguments":{"product":"Notion","pricingType":"Free","limit":3}}}'


Both `Content-Type` and `Accept` headers matter. The `Accept` value includes `text/event-stream` because MCP’s streamable HTTP transport can use event-stream responses.

The result repeats its payload in two forms:

- JSON text inside `content`, intended for a model to read.
- A machine-readable object in `structuredContent`, intended for code.

A simplified shape looks like this:

json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "..."
      }
    ],
    "structuredContent": {
      "found": true,
      "product": {
        "name": "Notion",
        "slug": "notion"
      },
      "alternatives": [],
      "externalAlternatives": []
    }
  }
}


For a program, parse `structuredContent` rather than trying to scrape the model-facing text. Check `found` before assuming that the named product exists, and handle both `alternatives` and `externalAlternatives`: the response has separate places for results inside and outside PeerPush’s own catalog.

List records shorten descriptions, while `peerpush_product_details` returns the fuller record. Fields documented for product records include:

- `name`, `tagline`, `websiteUrl`, and `peerpushUrl`
- `pricing`, `platforms`, `useCases`, `audiences`, and `categories`
- `community`, `verified`, `activeDeals`, and `uptime`
- `appStoreUrl`, `playStoreUrl`, `mcpServerUrl`, `cliInstallCommand`, and `apiDocsUrl`

`uptime` concerns the product’s **website** and contains a status and check time. It does not prove that the software’s API, app, or MCP server is operational.

The REST records expose still more context, including descriptions, badges, selected social fields, publication and update timestamps, active deals, and recent product updates. Community data can include upvotes, followers, comments, average and weighted ratings, and PeerPush-specific scores. These are useful signals for sorting candidates, but they are catalog engagement metrics, not an independent laboratory test of the software.

## Creating a product safely

`peerpush_create_product` is the one tool to treat differently from the other eight.

It accepts core listing fields such as name, tagline, description, website URL, and logo URL, with other fields optional. Official documentation also says creation requires a **contact email** so PeerPush knows who is behind the listing; that email is not published.

Creation returns a private, unclaimed product and a claim link. The inspected tool description identifies fields including:

- `id`
- `status`
- `claimUrl`
- `expiresAt`
- `claimedAt`

The workflow is:

1. Create the private listing.
2. Save `claimUrl` and note its `expiresAt` value.
3. Give the link privately to the person who should own the listing.
4. Have that person open it, sign in, claim the product, confirm its details, and choose a plan if desired.

Do not paste a claim link into a public issue, group chat, shared agent transcript, or public README. Anyone with that private route may have a path to taking control of the unclaimed listing. Do not let an agent “clean up” a conversation by discarding it either; the claim URL is the way back to an unclaimed product.

For REST creation, `POST /api/v1/products` requires an API key and a JSON body. A creation-status endpoint, `GET /api/v1/products/:id/status`, lets you check creation progress without repeatedly submitting the product.

## What independent checks say—and do not say

Third-party monitoring gives a more useful operational picture than simply repeating “fast and reliable.”

NestDaddy listed the server as version **1.4.0** with an **A grade, 90/100**, in its check on **December 23, 2026**. Its breakdown reported:

- **30/30** reliability points: the server answered all 30 daily checks in that window.
- A typical response time of **199 ms**, earning **16/20** speed points. Its scoring page says initialize responses under 150 ms earn full speed points.
- **9/9** tools with full descriptions.
- Descriptions for **32 of 55** tool inputs, leaving **23** undocumented inputs in that inspection.
- No tool rewrites detected during its 30-day stability window.
- A complete registry listing.

Those measurements are specific to NestDaddy’s checks and conditions. A 199 ms typical check response does not promise that a semantic search or comparison will finish equally quickly for every query.

Lazaretto, which inspects tool names, descriptions, schemas, and instructions for patterns associated with tool poisoning without calling the tools, reported that its **December 1, 2026** read matched none of its rules. It also reported seeing no advertised-tool change since its record-keeping began on **October 30, 2026**. Lazaretto explicitly notes that a clean read does not prove a server is harmless, because its operator can change tools later.

That is the right level of caution for any remote MCP server. The permission model matters as much as the description: eight PeerPush tools read catalog data, while `peerpush_create_product` can change external state. If you only want research and recommendations, use the discovery endpoint or deny creation through your client’s tool controls. For high-volume unattended workflows, prefer REST with a revocable API key and application-side logging.

## PeerPush MCP versus other ways to research software

PeerPush is strongest when you want **software discovery constrained by product metadata and community activity**. It is less automatically authoritative when you need exhaustive market coverage or independent verification.

- **Against a general web search:** PeerPush gives an agent consistent fields such as pricing type, audience, use case, and platform, plus direct comparison calls. General web search may find newer or more obscure products that are absent from PeerPush, and can reach official documentation directly. Use PeerPush to build a shortlist, then verify decisive claims with the vendors.
- **Against a traditional software review site:** PeerPush’s structured discovery and MCP-native integration are convenient for an agent. Large review platforms may have deeper review histories for established business software. PeerPush’s catalog breadth and review volume vary by product, so an empty result is not proof that no suitable tool exists.
- **Against searching GitHub or an MCP registry:** Those are better starting points when you already know you want open-source repositories or a particular MCP implementation. PeerPush covers broader software categories and adds alternatives, pricing, audiences, deals, and comparisons.
- **Against your own curated vendor list:** Your internal list wins when compliance, procurement rules, approved vendors, or existing contracts matter. PeerPush can suggest options outside that list, but its agent should be instructed not to override internal requirements.

A sound research workflow combines both: discover candidates with PeerPush, ask `peerpush_product_details` for each finalist, then have the agent check current pricing, documentation, security terms, and availability on the candidates’ official sites. This avoids presenting catalog pricing or engagement scores as fresh vendor-confirmed facts.

## Should you use it, and should you pay PeerPush?

Connect **peerpush mcp** if you want an assistant to produce better-structured software recommendations, alternatives, and comparisons without obtaining an API key. Start with `/api/mcp/discovery` for read-only hosted use, or `/api/mcp` for a personal assistant that may also need all nine tools.

The main limitations are just as clear:

- Results are bounded by PeerPush’s catalog and the quality of its records.
- Community engagement can rank a product without proving it is the best technical fit.
- Pricing and deal fields still deserve verification before a purchase.
- Shared-IP users need to consider the per-IP limits.
- Creation returns a private claim link that must be stored and shared securely.

For product makers, the paid decision is separate. [👉 Review PeerPush’s launch options and current checkout terms](https://peerpush.com/?atp=004xMu) only if you want your own product published or promoted. The free queue costs time, Standard Launch buys immediate placement for $45, and the higher packages buy featured exposure rather than guaranteed sales. Buying one of them is optional for everyone else—and completely unnecessary if your goal is simply to use the MCP server.

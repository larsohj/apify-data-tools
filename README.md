# Apify Data Tools

Usage examples for four hosted data tools on Apify. Each tool can be run from Apify Console, the Apify API, automation platforms, or an AI client through the Model Context Protocol (MCP).

This repository contains documentation, connection configurations, and an automation template. The services themselves are hosted on Apify; their implementation source code is not included.

## Tools

| Tool | Actor ID | Registry configuration |
| --- | --- | --- |
| [SEO Audit & Tech Stack Checker – AI Readiness](https://apify.com/elosral75/geo-seo-techstack-auditor) | `x35c5X34U6S8Ste0v` | [`servers/seo-audit-tech-stack/server.json`](servers/seo-audit-tech-stack/server.json) |
| [Clinical Trials Scraper & FDA Drug Recalls API](https://apify.com/elosral75/fda-clinical-trials-mcp) | `cZwJSnZ6z6IslDaC2` | [`servers/clinical-trials-fda-recalls/server.json`](servers/clinical-trials-fda-recalls/server.json) |
| [TED EU Tenders Scraper + UK Government Contracts](https://apify.com/elosral75/eu-uk-public-procurement-mcp) | `2zcSL020AfoYCDwVl` | [`servers/ted-eu-tenders/server.json`](servers/ted-eu-tenders/server.json) |
| [SEC EDGAR Scraper – 10-K, 8-K & Financial Data](https://apify.com/elosral75/sec-edgar-financial-intel-mcp) | `chsOEBhnVvAZEJzLz` | [`servers/sec-edgar-filings/server.json`](servers/sec-edgar-filings/server.json) |

The four tools are paid, pay-per-event Apify Actors. You need an [Apify account](https://console.apify.com/). Check each Store page's **Pricing** tab before running a tool, and use Apify's maximum cost per run setting to limit spending. Start with small limits.

For API and MCP use, create an API token in [Apify Console → Settings → API & Integrations](https://console.apify.com/settings/integrations). Keep it out of shared files and Git repositories.

## Apify Console
1. Open the tool's Store page from the table above and sign in to Apify.
2. Open the Actor to try or start it in Apify Console.
3. Switch the input to **JSON** and paste the corresponding example below, or fill in the input form.
4. Start the run and wait for it to finish.
5. Open the run's output or default dataset. Download the results or export them as JSON, CSV, or another available format.
6. To repeat the same search, save the input as an Apify task and attach a schedule.

## API examples with curl

Run these commands from the root of this repository. Set your token without putting it in your shell history:
```bash
read -rsp "Apify API token: " APIFY_TOKEN
echo
export APIFY_TOKEN
```

### SEO Audit & Tech Stack Checker – AI Readiness

Checks technical SEO, robots.txt and llms.txt for AI crawlers, detected web technologies, TLS certificates, and DNS email-security records. Returns scores and detected issues for each website.
```json
{
  "urls": [
    "https://example.com"
  ]
}
```
```bash
curl --fail-with-body --silent --show-error --request POST \
  "https://api.apify.com/v2/actors/elosral75~geo-seo-techstack-auditor/run-sync-get-dataset-items?format=json" \
  --header "Authorization: Bearer $APIFY_TOKEN" \
  --header "Content-Type: application/json" \
  --data-binary @examples/input/seo-audit-tech-stack.json
```

### Clinical Trials Scraper & FDA Drug Recalls API

Searches ClinicalTrials.gov studies and openFDA recall and drug records. Returns structured results with links to the original sources. For informational use only; this is not medical advice.
```json
{
  "queries": [
    {
      "type": "clinical_trials",
      "condition": "Type 2 Diabetes",
      "status": "RECRUITING",
      "limit": 5
    },
    {
      "type": "fda_recalls",
      "category": "drug",
      "classification": "Class I",
      "status": "Ongoing",
      "limit": 5
    }
  ]
}
```
```bash
curl --fail-with-body --silent --show-error --request POST \
  "https://api.apify.com/v2/actors/elosral75~fda-clinical-trials-mcp/run-sync-get-dataset-items?format=json" \
  --header "Authorization: Bearer $APIFY_TOKEN" \
  --header "Content-Type: application/json" \
  --data-binary @examples/input/clinical-trials-fda-recalls.json
```

### TED EU Tenders Scraper + UK Government Contracts

Searches EU Tenders Electronic Daily (TED), UK Contracts Finder, and UK Find a Tender. Returns normalized notices with the buyer, deadlines, values, and links to the official notice.
```json
{
  "keyword": "software",
  "country": "DE",
  "cpvPrefix": "72",
  "sources": [
    "eu_ted"
  ],
  "stage": "tender",
  "openOnly": true,
  "limit": 10
}
```
```bash
curl --fail-with-body --silent --show-error --request POST \
  "https://api.apify.com/v2/actors/elosral75~eu-uk-public-procurement-mcp/run-sync-get-dataset-items?format=json" \
  --header "Authorization: Bearer $APIFY_TOKEN" \
  --header "Content-Type: application/json" \
  --data-binary @examples/input/ted-eu-tenders.json
```

### SEC EDGAR Scraper – 10-K, 8-K & Financial Data

Retrieves filing metadata for forms such as 10-K, 10-Q, and 8-K. Set `mode` to `financials` for XBRL financial data, or to `search` with `searchQuery` for full-text search. Not financial advice.
```json
{
  "mode": "filings",
  "tickers": [
    "AAPL"
  ],
  "forms": [
    "10-K",
    "10-Q",
    "8-K"
  ],
  "maxResults": 10
}
```
```bash
curl --fail-with-body --silent --show-error --request POST \
  "https://api.apify.com/v2/actors/elosral75~sec-edgar-financial-intel-mcp/run-sync-get-dataset-items?format=json" \
  --header "Authorization: Bearer $APIFY_TOKEN" \
  --header "Content-Type: application/json" \
  --data-binary @examples/input/sec-edgar-filings.json
```

### UK tenders and SEC financial data

To search only UK tenders, use the same tender endpoint with:
```json
{
  "keyword": "software",
  "country": "GB",
  "sources": [
    "uk_contracts_finder",
    "uk_find_a_tender"
  ],
  "stage": "tender",
  "openOnly": true,
  "limit": 10
}
```

Omit `country` and set `sources` to `["eu_ted", "uk_contracts_finder", "uk_find_a_tender"]` to search all three portals. Use `stage: "award"` and `openOnly: false` to retrieve contract awards.

To retrieve SEC financial data, use the SEC endpoint with:
```json
{
  "mode": "financials",
  "tickers": [
    "AAPL"
  ],
  "periods": 2
}
```

The synchronous endpoint waits up to 300 seconds. For longer jobs, [start an asynchronous run](https://docs.apify.com/api/v2/act-runs-post), wait until it finishes, and read its default dataset.

## MCP clients

Each tool exposes a separate Streamable HTTP endpoint. Every request requires `Authorization: Bearer` followed by your Apify API token.

| Tool | MCP endpoint |
| --- | --- |
| SEO Audit & Tech Stack Checker – AI Readiness | `https://elosral75--geo-seo-techstack-auditor.apify.actor/mcp` |
| Clinical Trials Scraper & FDA Drug Recalls API | `https://elosral75--fda-clinical-trials-mcp.apify.actor/mcp` |
| TED EU Tenders Scraper + UK Government Contracts | `https://elosral75--eu-uk-public-procurement-mcp.apify.actor/mcp` |
| SEC EDGAR Scraper – 10-K, 8-K & Financial Data | `https://elosral75--sec-edgar-financial-intel-mcp.apify.actor/mcp` |

Remove any servers you do not need from the configuration examples.

### Cursor

Set `APIFY_TOKEN` in the environment from which Cursor starts. Add the contents of [examples/cursor-mcp.json](examples/cursor-mcp.json) to `~/.cursor/mcp.json`, merging it with any existing `mcpServers`. If you use a project-level `.cursor/mcp.json`, keep using the environment variable rather than writing a token into the file.
```json
{
  "mcpServers": {
    "ted-eu-tenders": {
      "url": "https://elosral75--eu-uk-public-procurement-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

If Cursor was launched from the desktop and cannot see the variable, launch it from a terminal where the variable is set.

### Claude Desktop

Claude Desktop can connect through the third-party [mcp-remote](https://github.com/geelen/mcp-remote) bridge, which requires Node.js. Open Claude Desktop settings, go to **Developer**, and select **Edit Config**. Merge [examples/claude-desktop-config.json](examples/claude-desktop-config.json) into your local `claude_desktop_config.json`, replace every `YOUR_APIFY_TOKEN` with your token, and restart Claude Desktop. Do not share or commit the completed file.

The configuration for one server is:
```json
{
  "mcpServers": {
    "ted-eu-tenders": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://elosral75--eu-uk-public-procurement-mcp.apify.actor/mcp",
        "--transport",
        "http-only",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Code

With `APIFY_TOKEN` set in your terminal, add a server:
```bash
claude mcp add --transport http seo-audit-tech-stack https://elosral75--geo-seo-techstack-auditor.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http clinical-trials-fda-recalls https://elosral75--fda-clinical-trials-mcp.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http ted-eu-tenders https://elosral75--eu-uk-public-procurement-mcp.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
claude mcp add --transport http sec-edgar-filings https://elosral75--sec-edgar-financial-intel-mcp.apify.actor/mcp --header "Authorization: Bearer $APIFY_TOKEN"
```

Then run `claude mcp list` to check the connections.

### Example MCP tool calls

| Registry directory | Tool | Arguments |
| --- | --- | --- |
| `seo-audit-tech-stack` | `audit_website_geo_seo` | `{"url":"https://example.com"}` |
| `clinical-trials-fda-recalls` | `search_clinical_trials` | `{"condition":"Type 2 Diabetes","status":"RECRUITING","limit":5}` |
| `ted-eu-tenders` | `search_public_tenders` | `{"keyword":"software","country":"DE","cpvPrefix":"72","limit":10}` |
| `sec-edgar-filings` | `get_company_filings` | `{"query":"AAPL","forms":["10-K","8-K"],"limit":10}` |

### Apify's central MCP server

Alternatively, add the following URL as a custom connector in Claude at **Customize → Connectors → Add custom connector**, or in Cursor, and sign in with Apify OAuth:
```text
https://mcp.apify.com?tools=elosral75/geo-seo-techstack-auditor,elosral75/fda-clinical-trials-mcp,elosral75/eu-uk-public-procurement-mcp,elosral75/sec-edgar-financial-intel-mcp
```

See the [Apify MCP documentation](https://docs.apify.com/platform/integrations/mcp) for details.

## Automation with Make, n8n, and Zapier

Use any tool from the table above. Paste the JSON example for that tool into the automation's input field. Where an identifier is required, use `elosral75~<actor-name>`, for example `elosral75~eu-uk-public-procurement-mcp`.

### Make
1. Create a scenario and add an **Apify → Run an Actor** module. Connect your Apify account.
2. Select one of the tools and provide its JSON input. Enable **Run synchronously**.
3. Add **Apify → Get Dataset Items** and map the run's default dataset ID.
4. Add a destination module, such as **Google Sheets → Bulk Add Rows**, and map the returned fields.
5. Run the scenario once to test it, then set its schedule and activate it.

For longer runs, start the Actor asynchronously and use a second scenario with the **Watch Actor Runs** trigger. See [Apify's Make guide](https://docs.apify.com/platform/integrations/make).

### n8n
1. Install the official Apify community node `@apify/n8n-nodes-apify`. On self-hosted n8n, use **Settings → Community Nodes**. On n8n Cloud, search for Apify in the nodes panel.
2. Add a trigger, such as **Schedule Trigger**, followed by an **Apify** node. Connect your Apify credentials.
3. Choose the **Actors** resource and **Run and Get Dataset** operation. Select the Actor by its ID and enter the JSON input.
4. Connect the output to another node, such as **Google Sheets → Append Row**.

A ready-made workflow is available in [templates](templates/README.md). See [Apify's n8n guide](https://docs.apify.com/platform/integrations/n8n).

### Zapier
1. Create a Zap and choose a trigger, such as **Schedule by Zapier**.
2. Add an **Apify** action and connect your Apify account.
3. Choose **Run Actor and fetch results**, select the tool, and provide its JSON input.
4. Map the returned data to your destination, using a looping step if you need to process each result separately.
5. Test the Zap before turning it on.

For longer runs, use **Run Actor** without waiting and a second Zap triggered by **Finished Actor Run**, followed by **Fetch Dataset Items**. See [Apify's Zapier guide](https://docs.apify.com/platform/integrations/zapier).

## Data use and disclaimer

These tools are independent services and are not affiliated with or endorsed by Apify, the European Union, the UK government, the US Food and Drug Administration, ClinicalTrials.gov, or the US Securities and Exchange Commission. Product names belong to their respective owners.

Check the original sources before relying on results. Respect the terms and licenses of the underlying data, and audit only websites that you are authorized to check. If results contain personal data, process them only when you have a lawful basis and follow applicable privacy laws.

Some tender data is provided under the [Open Government Licence](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Contains public sector information licensed under the Open Government Licence v3.0. EU tender data comes from [TED](https://ted.europa.eu/).

## License

The documentation and examples in this repository are available under the [MIT License](LICENSE), except that metadata submitted to the MCP Registry is dedicated to the public domain under CC0 1.0 as described in the [registry terms](https://github.com/modelcontextprotocol/registry/blob/main/docs/modelcontextprotocol-io/terms-of-service.mdx). This license does not cover the hosted Actor implementations or data returned by third-party sources.

# Weekly EU & UK tender alerts to Google Sheets

Every Monday at 08:00 (Europe/Oslo), this n8n workflow searches for open software and IT tenders published during the previous seven days. The sample searches are `software` tenders with CPV prefix `72` in **Germany** and the **United Kingdom**, with up to 20 results per region.

[Download the workflow JSON](weekly-eu-uk-tender-alerts-google-sheets.json)

Flow: **Every Monday** or **Test manually** → **Configure search** → **Search EU tenders** → **Search UK tenders** → **Read existing tenders** → **Prepare new tender rows** → **Append new tenders to Google Sheets**.

## Requirements
- An n8n instance with the official `@apify/n8n-nodes-apify` community node.
- An Apify account and an Apify API token from [Settings → API & Integrations](https://console.apify.com/settings/integrations).
- A Google account and a Google spreadsheet.

Each execution starts two runs of [TED EU Tenders Scraper + UK Government Contracts](https://apify.com/elosral75/eu-uk-public-procurement-mcp). Both runs are billable according to the Actor's pricing. The template sets a maximum of $0.50 per run, which you can change in each Apify node.

## Import and configure
1. **Install the Apify node.** In self-hosted n8n, open **Settings → Community Nodes → Install** and enter `@apify/n8n-nodes-apify`. In n8n Cloud, search for **Apify** in the nodes panel and install it.
2. **Prepare Google Sheets.** Create a spreadsheet and name a tab `Tenders`. In row 1, enter the following headers exactly, one per cell:
```text
Tender key | Title | Buyer | Country | Source | CPV codes | Estimated value | Currency | Published | Deadline | URL
```
   Alternatively, download [google-sheets-headers.csv](google-sheets-headers.csv) and import it into the spreadsheet.

3. **Import the workflow.** Download `weekly-eu-uk-tender-alerts-google-sheets.json` to your computer. In n8n, create a new workflow, open the workflow menu (**…**), and choose **Import JSON** (called **Import from File** in older versions). You can also paste the JSON contents onto the canvas.
4. **Connect Apify.** Open both **Search EU tenders** and **Search UK tenders** and select your Apify credentials. Both nodes already select the public tender Actor. If n8n asks you to reselect it, choose **ID** and enter `2zcSL020AfoYCDwVl`.
5. **Connect Google Sheets.** Open **Read existing tenders** and **Append new tenders to Google Sheets**. Select your Google Sheets OAuth2 credentials in both. In both nodes, select the same spreadsheet and the `Tenders` tab.
6. **Customize the search.** Edit **Configure search**:
   - `keyword`: search term, initially `software`.
   - `euCountry`: EU/EEA country code, initially `DE`. For example, use `FR`, `SE`, or `NO`.
   - `cpvPrefix`: category prefix, initially `72` for IT services. Clear it to search all categories.
   - `limitPerRegion`: maximum results for each of the two searches, initially `20` (allowed range: 1–100).

   Change the weekday or time in **Every Monday** if needed.
7. **Test.** Execute **Test manually** by opening that node and executing the workflow from it. Check that the tenders appear in Google Sheets.
8. **Enable weekly runs.** Save and publish (activate) the workflow. The imported workflow is inactive until you do this.

## Duplicate handling and limitations

The workflow compares each returned tender's portal and identifier with the `Tender key` column and appends only unseen tenders. Do not rename that column, and do not delete rows if you want the workflow to remember those tenders. If there are no new tenders, nothing is appended.

The Actor's input panel may offer an option to return only records that are new since the previous run. If your Actor version provides such an option, you can add the field and value shown there to the `input` object in both Apify nodes to reduce the data returned by the Actor. The spreadsheet comparison continues to work either way.

The search returns at most the configured limit per region. If a broad search reaches that limit every week, narrow the keyword or raise the limit, keeping costs in mind.

Rows are written as raw values so that text from tender notices is not interpreted as spreadsheet formulas.

If an Actor or Google Sheets request fails, the workflow stops and shows the error in n8n's execution history. Check the failed execution and your Apify runs before rerunning. Avoid running two executions against the same spreadsheet at the same time, because concurrent executions could append duplicates.

# State tax data

Taxes on cell phone bills, everyday essentials and alcohol in all 50 states and DC, from [Receipt Maker Company](https://www.receiptmakercompany.com). Each table is a CSV for spreadsheets and a JSON file with its sources and notes, and both are free to reuse under [CC BY 4.0](LICENSE) with a credit line.

These files are copies of the downloads the site serves at `https://www.receiptmakercompany.com/data/`, byte for byte. The same figures come from a free JSON API and an MCP server, described below and on the site's [developers page](https://www.receiptmakercompany.com/developers).

## Files

| File | Table |
| --- | --- |
| [data/phone-bill-taxes-by-state-2026.csv](data/phone-bill-taxes-by-state-2026.csv) | Phone Bill Taxes by State, 2026, CSV |
| [data/phone-bill-taxes-by-state-2026.json](data/phone-bill-taxes-by-state-2026.json) | Phone Bill Taxes by State, 2026, JSON with sources and notes |
| [data/essentials-tax-by-state-2026.csv](data/essentials-tax-by-state-2026.csv) | Sales Tax on Groceries, Diapers and Period Products by State, 2026, CSV |
| [data/essentials-tax-by-state-2026.json](data/essentials-tax-by-state-2026.json) | Sales Tax on Groceries, Diapers and Period Products by State, 2026, JSON with sources and notes |
| [data/alcohol-taxes-by-state-2026.csv](data/alcohol-taxes-by-state-2026.csv) | Alcohol Taxes by State, 2026, CSV |
| [data/alcohol-taxes-by-state-2026.json](data/alcohol-taxes-by-state-2026.json) | Alcohol Taxes by State, 2026, JSON with sources and notes |

Every CSV row ends with a `rates_as_of` column and a `credit` column, so each row keeps its date and credit line wherever it's copied. Column names end in their unit, such as `_pct` for a percentage and `_usd` for dollars.

## Phone bill taxes by state

[Phone Bill Taxes by State, 2026](https://www.receiptmakercompany.com/tools/phone-bill-taxes-by-state) gives the state and local taxes and fees on a cell phone bill in every state and DC, plus the federal Universal Service Fund charge. Dollar figures are for one line on a typical $33.14 plan.

State and local rates come from the Tax Foundation's yearly wireless tax report, as of July 2026. The federal charge uses the FCC's contribution factor for October to December 2026. DC is included but not ranked, as in the report. Its rate would place it 30th.

Local taxes differ from city to city, and the report uses the average of two cities in each state. Flat fees count for more on a cheap line than on an expensive one. Some of your plan may be internet access, which states can’t tax. And carriers often add their own fees, which aren’t taxes and aren’t counted here.

The federal line changes every quarter, and we update it when the FCC sets a new rate. State and local rates are updated once a year, when the Tax Foundation publishes its report.

Sources:

- [Tax Foundation, “Taxes on Wireless Services: Cell Phone Tax Rates by State, 2026”](https://taxfoundation.org/data/all/state/wireless-taxes-cell-phone-tax-rates-by-state-2026/)
- [Tax Foundation, 2026 wireless report data download](https://taxfoundation.org/wp-content/uploads/2026/09/2026_Wireless_Report_data.xlsx)
- [FCC Public Notice DA 26-946, Proposed Fourth Quarter 2026 Universal Service Contribution Factor](https://docs.fcc.gov/public/attachments/DA-26-946A1.pdf)

## Sales tax on essentials by state

[Sales Tax on Groceries, Diapers and Period Products by State, 2026](https://www.receiptmakercompany.com/tools/essentials-tax-by-state) gives each state's sales tax rule for groceries, diapers, period products and over-the-counter medicine. Every rule has its state and local rate and a link to the state's own source. The yearly dollar figures are for a household with average grocery and medicine spending, one child in diapers and one person buying period products.

The rules are as of November 24, 2026, and the average local rates as of January 1, 2026.

Local rates differ from town to town; we use the Tax Foundation’s average local rate for each state, or the largest city’s rate where a local tax only applies to some items. States also define these items differently. Candy and soft drinks are often taxed even where groceries aren’t, and some exemptions cover only children’s diapers.

We don’t include income tax credits (Hawaii and Idaho), temporary holidays, or items a state defines differently from these four.

Sources:

- [Tax Foundation, “State and Local Sales Tax Rates, 2026”](https://taxfoundation.org/data/all/state/sales-tax-rates/)
- [U.S. Bureau of Labor Statistics, Consumer Expenditure Surveys, 2025, Table 2500](https://www.bls.gov/cex/tables/calendar-year/mean/cu-all-detail-2025.xlsx)
- [National Diaper Bank Network, “What is diaper need?” (June 2024)](https://nationaldiaperbanknetwork.org/wp-content/uploads/NDBN_DiaperNeed_Overview_June_2024-.docx.pdf)
- [Massengale, Bowman, Comer and Van Ness, “Breaking the period product insecurity cycle,” Women’s Health, 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11273700/)

## Alcohol taxes by state

[Alcohol Taxes by State, 2026](https://www.receiptmakercompany.com/tools/alcohol-taxes-by-state) counts the taxes on one six-pack of beer, one bottle of wine and one bottle of spirits at average prices in every state and DC. It separates the federal and state excise taxes already in the shelf price from the taxes added at checkout. Rates are as of November 25, 2026.

Mississippi, New Hampshire, Pennsylvania, Utah and Wyoming aren’t ranked. They’re control states, where the state sells or distributes wine and sets its price. The Tax Foundation has no effective rate for them, so we leave them out of any ranking that includes wine rather than estimate.

Prices vary, and so do local taxes. We use each state’s average local sales tax rate, and the most populous city’s rate for local alcohol taxes. Some states also tax beer differently by store, container or strength.

Smaller brewers, wineries and distillers pay less on their first barrels and gallons; we use the general rates.

Sources:

- [Tax Foundation, “Beer Taxes by State, 2026”](https://taxfoundation.org/data/all/state/beer-taxes-by-state/)
- [Tax Foundation, “Wine Taxes by State, 2026”](https://taxfoundation.org/data/all/state/wine-taxes-by-state/)
- [Tax Foundation, “Distilled Spirits Taxes by State, 2026”](https://taxfoundation.org/data/all/state/distilled-spirits-taxes/)
- [TTB, Tax and Fee Rates](https://www.ttb.gov/taxes/tax-audit/tax-and-fee-rates)
- [Tax Foundation, “State and Local Sales Tax Rates, 2026”](https://taxfoundation.org/data/all/state/sales-tax-rates/)
- [BLS Average Price Data, malt beverages, per 16 oz. (APU0000720111)](https://data.bls.gov/timeseries/APU0000720111)
- [BLS Average Price Data, red and white table wine, per 1 liter (APU0000720311)](https://data.bls.gov/timeseries/APU0000720311)
- [BLS Average Price Data, vodka, per 1 liter (APU0000720222)](https://data.bls.gov/timeseries/APU0000720222)

## Free API

`https://www.receiptmakercompany.com/api/v1` answers with the same figures as JSON. It needs no key or sign-up, and any website may call it from a browser.

- `GET /api/v1/phone-bill-taxes?state=CA&bill_amount=120` gives the taxes and fees on a phone bill of that amount.
- `GET /api/v1/essentials-sales-tax?state=TN` gives the sales tax on the four essentials.
- `GET /api/v1/alcohol-taxes?state=IL` gives the taxes on beer, wine and spirits.
- `GET /api/v1/templates?query=walmart` finds a free receipt template for a store or a kind of receipt.

Leave out `state` to get all 50 states and DC, ranked. The [OpenAPI 3.1 file](https://www.receiptmakercompany.com/openapi.json) describes every parameter and answer. Each IP address can make 120 requests a minute, counted together with the MCP server.

## MCP server

AI apps that take custom MCP connectors can add the server at `https://www.receiptmakercompany.com/mcp`. It speaks Streamable HTTP, needs no sign-in, and is listed in the official MCP Registry as `com.receiptmakercompany/tools`.

Its tools are `phone_bill_taxes`, `essentials_sales_tax` and `alcohol_taxes`, which answer for one state or rank them all, and `find_template`, which finds a receipt template. They give the same answers as the API.

In Claude Code, for example, it's added with one command.

```
claude mcp add --transport http receipt-maker-company https://www.receiptmakercompany.com/mcp
```

Apps configured with JSON take the address as a remote server.

```json
{
  "mcpServers": {
    "receipt-maker-company": {
      "url": "https://www.receiptmakercompany.com/mcp"
    }
  }
}
```

## Agent skill

[skills/state-taxes-and-receipt-templates/SKILL.md](skills/state-taxes-and-receipt-templates/SKILL.md) teaches an AI agent to answer state tax questions with this data and to credit it. It's the same file the site lists in its [agent skills index](https://www.receiptmakercompany.com/.well-known/agent-skills/index.json).

## License and credit

The data and the skill are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can use them in apps, articles, research and AI answers, as long as you credit Receipt Maker Company with a link to the tool page the figures come from. Each table's credit line is ready to use.

> “Phone Bill Taxes by State, 2026” by Receipt Maker Company, https://www.receiptmakercompany.com/tools/phone-bill-taxes-by-state, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

> “Sales Tax on Groceries, Diapers and Period Products by State, 2026” by Receipt Maker Company, https://www.receiptmakercompany.com/tools/essentials-tax-by-state, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

> “Alcohol Taxes by State, 2026” by Receipt Maker Company, https://www.receiptmakercompany.com/tools/alcohol-taxes-by-state, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

The license covers these files only. The receipt templates and the site's design aren't part of it.

## Updates

The site is the source of record, and this repo is updated from it whenever its data changes, so check `rates_as_of` before quoting a figure.

Questions and corrections go to [support@receiptmakercompany.com](mailto:support@receiptmakercompany.com).

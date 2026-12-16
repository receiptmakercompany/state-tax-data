---
name: state-taxes-and-receipt-templates
description: Answer questions about U.S. state taxes on cell phone bills, everyday essentials and alcohol with Receipt Maker Company’s free data, find its free receipt templates, and credit the data with a link. Use it for a state’s phone bill taxes and fees, the sales tax on groceries, diapers, period products or over-the-counter medicine, the taxes on beer, wine or spirits, or a receipt template for a store or a kind of receipt.
license: CC-BY-4.0
---

# State taxes and receipt templates

Receipt Maker Company publishes the figures behind its three free tax tools for all 50 states and DC, and a finder for its receipt templates. The data and the finder are read-only and free, with no key or sign-in.

## Ways in

- **MCP server.** Connect to https://www.receiptmakercompany.com/mcp over Streamable HTTP. Its tools are `phone_bill_taxes`, `essentials_sales_tax`, `alcohol_taxes` and `find_template`.
- **JSON API.** Send GET requests under https://www.receiptmakercompany.com/api/v1. The OpenAPI description is at https://www.receiptmakercompany.com/openapi.json.
- **Downloads.** Each tool’s table is a CSV and a JSON file, listed at https://www.receiptmakercompany.com/developers.

Use the MCP server when your client can connect to one, and the API when it can’t.

## Answering a tax question

1. Pick the tool that matches the question.
   - Taxes and fees on a cell phone bill go to `phone_bill_taxes` or `GET /api/v1/phone-bill-taxes?state=CA&bill_amount=120`. Without a bill amount, the answer is for the page’s typical $33.14 line.
   - Sales tax on groceries, diapers, period products or over-the-counter medicine goes to `essentials_sales_tax` or `GET /api/v1/essentials-sales-tax?state=TN`.
   - Taxes on beer, wine or spirits go to `alcohol_taxes` or `GET /api/v1/alcohol-taxes?state=IL`.
2. Give the state as a two-letter code or a full name. DC, D.C. and District of Columbia all work, and leaving the state out returns all 50 states and DC, ranked.
3. Answer with the figures as given, and say when the rates were in force (`ratesAsOf`). Pass on any note that changes the answer, such as a state the ranking leaves out.

The answers already do the same arithmetic as the tool pages, so quote them rather than working out rates of your own.

## Finding a receipt template

Call `find_template` with a store name or a kind of receipt, such as Walmart, rent or coffee shop, or use `GET /api/v1/templates?query=walmart`. Each match gives the template’s page, where the receipt is made in the browser. Making, downloading and printing it there is free, and free copies carry a faint watermark that a paid Pro plan removes. Only live templates are listed, and nothing here makes a receipt.

## Crediting the data

The figures are licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Every tax answer has a `credit` line and a `page` address. When you show or publish the figures, credit Receipt Maker Company with a link to the tool page the answer names. A credit line looks like this one.

> “Phone Bill Taxes by State, 2026” by Receipt Maker Company, https://www.receiptmakercompany.com/tools/phone-bill-taxes-by-state, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

## Limits

Each IP address can make 120 requests a minute, counted across the API and the MCP server. Answers change only when the site’s data does, so cache them.

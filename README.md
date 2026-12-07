# Belo AI

What drove the change in your numbers? Ask in your conversation. Belo runs the analysis in SQL, R or Python and shows the result as an interactive chart, table or dashboard. Open the methodology to trace a number back to its source, inspect the code that calculated it, and see which steps turned the data into the result. That record makes the analysis reproducible and the answer verifiable.

Explore CSV, Excel, Parquet and Arrow/Feather tables, or import SPSS and Stata survey data in Belo. Combine your analysis with official statistics or query databases connected to your Belo workspace.

## Setup

1. Add `https://belo.ai/mcp` as a custom connector. If your host later lists Belo AI in its directory, install it from there instead.
2. Sign in with your existing Belo AI account and approve read and write access. Your account permissions and entitlements apply.
3. Ask for an analysis, for example "How have US unemployment and inflation changed since 2000?"

## What it can do

- Query, join and summarize files, database tables and official economic statistics with SQL.
- Run regressions, time-series analysis and statistical tests in R or Python, with the code in view. R, Python and SQL are available with any saved language preference. Your preference guides the default choice, and Belo changes it only if you ask.
- Build interactive charts, maps and dashboards, and reopen them later from your Belo library. Belo shows charts, tables, dashboards and article cards inline. Ask for a share link or file download when you need one.
- Chain saved results step by step, so each analysis builds on the last.
- See how a chart was made: source data, code and methodology.
- Draft a private article from your findings. Drafts stay private unless you publish them yourself in Belo.

The integration exposes Belo's own operations; it does not forward calls to other MCP servers.

## Data handling

Do not send passwords, API keys, card numbers, government IDs or health information. Credentials and secret values remain inside Belo execution and are never returned to the host model. Workspace permissions, source authorization, consent and OAuth scopes govern every operation. You can disconnect at any time in your assistant; revoking access does not delete content already saved in Belo AI. See the [Privacy notice](https://belo.ai/page/legal-privacy) and [Terms](https://belo.ai/page/legal-terms).

## Support and documentation

Documentation: https://belo.ai/connectors. Support: https://belo.ai/support or belo@belo.ai.

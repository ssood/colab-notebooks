# Financial Statement Viewers

Small utility notebooks for pulling and viewing company financial statements and ESG scores from different sources/markets.

## Notebooks

| Notebook | What it does | Key libraries |
|---|---|---|
| [`Viewing_UK_Financial_Statements.ipynb`](./Viewing_UK_Financial_Statements.ipynb) | Pulls and displays UK-listed company financial statements via Yahoo Finance | `pandas`, `yfinance` |
| [`Viewing_US_SEC_Financial_Statements_EDGAR.ipynb`](./Viewing_US_SEC_Financial_Statements_EDGAR.ipynb) | Pulls and displays US company financial statements directly from SEC EDGAR filings (via the `edgartools` library). Renamed from "Copy of Viewing-Financial-Statements.ipynb" for clarity — it's a distinct US/EDGAR-based notebook, not a duplicate of the UK one. | `edgar` |
| [`ESG_UK_listed.ipynb`](./ESG_UK_listed.ipynb) | ESG scoring/analysis for UK-listed companies | `pandas`, `yfinance`, `plotly` |

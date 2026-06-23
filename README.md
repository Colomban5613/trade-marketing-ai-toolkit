# Trade Marketing AI Toolkit

> An open-source Python toolkit that leverages Large Language Models to automate and enhance trade marketing operations for FMCG brands and distributors.

## Overview

Trade Marketing AI Toolkit is a collection of open-source utilities designed to help trade marketing professionals, analysts, and developers automate repetitive tasks, generate data-driven insights, and improve commercial execution efficiency. The project integrates with Claude AI (Anthropic) to provide intelligent analysis of sales data, promotional planning, and category management.

This project is built and maintained by a trade marketing practitioner with 2+ years of hands-on experience in commercial operations, with a focus on making AI accessible to non-technical professionals in the FMCG sector.

## Features

- **Promo ROI Analyzer** - Automatically evaluate the return on investment of promotional campaigns using historical sell-out data
- **Assortment Recommender** - Suggest optimal product assortments per channel using AI-powered category analysis
- **Competitor Price Tracker** - Parse and analyze publicly available pricing data to benchmark competitive positioning
- **Sell-Out Forecaster** - Generate weekly sell-out forecasts per SKU and per retailer using trend analysis
- **Planogram Generator** - Create shelf layout recommendations based on sales velocity and brand guidelines
- **Reporting Automation** - Generate PowerPoint and Excel trade marketing reports from raw data inputs

## Use Case

This toolkit is aimed at:
- Trade marketing managers at FMCG companies
- Key account managers seeking data-driven negotiation support
- Category managers looking to automate shelf performance reporting
- Students and researchers studying commercial operations and AI integration

## Tech Stack

- Python 3.10+
- Anthropic Claude API (claude-3-5-sonnet)
- pandas, openpyxl, matplotlib
- FastAPI (for REST endpoints)
- Google Sheets API integration

## Why Claude?

Claude is used as the core reasoning engine for tasks that require nuanced understanding of commercial context — such as interpreting promotional mechanics, summarizing buyer feedback, or generating structured reports from unstructured data. The goal is to make Claude's capabilities available to trade marketing teams without requiring deep technical expertise.

## Installation

```bash
git clone https://github.com/Colomban5613/trade-marketing-ai-toolkit
cd trade-marketing-ai-toolkit
pip install -r requirements.txt
```

## Roadmap

- [ ] v0.1 - Promo ROI Analyzer (in progress)
- [ ] v0.2 - Assortment Recommender
- [ ] v0.3 - Sell-Out Forecaster with LLM commentary
- [ ] v1.0 - Full dashboard with Streamlit UI

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. This project follows the [Contributor Covenant](https://www.contributor-covenant.org/) code of conduct.

## License

MIT License — free to use, modify, and distribute.

## Author

**Colomban Cavelier de Cuverville**  
Master's student in Business & Trade Marketing — ISG Paris  
GitHub: [@Colomban5613](https://github.com/Colomban5613)

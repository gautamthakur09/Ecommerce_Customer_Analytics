# Olist Ecommerce Customer Analytics

An interactive Microsoft Power BI analytics dashboard for exploring Olist ecommerce sales, customer behavior, delivery performance, payment patterns, and RFM customer segments.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data: Olist](https://img.shields.io/badge/Data-Olist-brightgreen)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Overview

Ecommerce businesses need a clear view of revenue, customers, delivery quality, and payment behavior across time and geography. This project turns the public Olist Brazilian ecommerce dataset into a single Power BI report that helps users identify sales trends, repeat customers, late deliveries, payment preferences, and high-value customer segments.

The report combines an executive overview with dedicated pages for sales, customers, delivery, payments, and insights. It uses DAX for calculations and RFM segmentation, Power Query M for data preparation, and a Microsoft Power BI data model.

## Key Features

- Executive KPI overview for sales, orders, average order value, and delivery quality
- Sales analysis by time, product category, seller, state, and freight cost
- Customer analysis for repeat customers, spend, order frequency, and RFM segments
- Delivery analysis for late orders, delivery duration, delay duration, and review scores
- Payment analysis for payment method, installment count, order value, and payment mix
- Automated insight text for late reviews, late delivery regions, leading categories, repeat customers, payments, and peak sales months
- Interactive slicers and filterable report visuals
- Documented DAX, Power Query, calculated tables, relationships, and modeling decisions

## Tech Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Report authoring, semantic model, and interactive dashboards |
| DAX | Calculated columns, measures, calculated tables, and insight text |
| Power Query M | Data cleaning and transformation |
| Olist Brazilian Ecommerce dataset | Source ecommerce, customer, order, product, payment, review, and geolocation data |
| KPI by Powerviz | Custom KPI visual embedded in the PBIX file |

This project does not use a Python package manager or Node.js package manager. It has no application runtime dependencies or `requirements.txt`/`package.json` dependencies. A dependency-free placeholder [requirements.txt](requirements.txt) is included to make the absence of Python dependencies explicit.

## Project Structure

```text
.
├── Olist_Ecommerce_Customer_Analytics.pbix  # Power BI report and data model
├── DAX_Formulas.md                         # DAX and Power Query formula reference
├── Formula                                 # Reserved formula placeholder
├── Overview.png                            # Executive overview screenshot
├── Sales.png                               # Sales page screenshot
├── Customers.png                           # Customers and RFM page screenshot
├── Delivery.png                            # Delivery page screenshot
├── Payment.png                             # Payments page screenshot
├── Insights and Recommendations.png        # Insights page screenshot
├── Models.png                              # Data model screenshot
├── README.md                               # Project documentation
├── CONTRIBUTING.md                         # Contribution workflow
├── LICENSE                                 # MIT license
├── requirements.txt                        # No Python dependencies
└── .gitignore                              # Power BI and local workspace exclusions
```

## Prerequisites

- Microsoft Windows is recommended for Power BI Desktop
- Microsoft Power BI Desktop (current or compatible version)
- The `KPIViz` / KPI by Powerviz custom visual, if it is not already bundled or permitted by your Power BI environment
- Basic familiarity with Power BI Desktop, data models, DAX, and Power Query

Power BI Desktop is required to open and modify the `.pbix` report.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/gautamthakur09/Ecommerce_Customer_Analytics.git
   cd Ecommerce_Customer_Analytics
   ```

2. Download or confirm the presence of the source PBIX file:

   ```text
   Olist_Ecommerce_Customer_Analytics.pbix
   ```

3. Open `Olist_Ecommerce_Customer_Analytics.pbix` in Microsoft Power BI Desktop.

4. If prompted, approve or configure the embedded custom visual and data-source credentials.

5. Refresh the model if Power BI identifies changed or unavailable source data.

## Usage

Open the PBIX file in Power BI Desktop, wait for the model to load, and use the report tabs to navigate:

- **Executive Overview**
- **Sales**
- **Customers**
- **Delivery**
- **Payments**
- **Insights and Recommendations**

Use slicers and report interactions to filter dashboards. For example, select a time period or state and observe the KPIs and visualizations update across the report.

To inspect or update calculations:

1. Open **Table view** or **Model view**.
2. Find measures in the `_Measures` table.
3. Review or modify formulas in the DAX formula bar.
4. Use **Transform data** to inspect Power Query M steps.

The complete formula reference is maintained in [DAX_Formulas.md](DAX_Formulas.md).

## Configuration / Environment Variables

This project does not require environment variables or a configuration file. Power BI data-source paths and credentials are controlled inside Power BI Desktop when opening or refreshing the PBIX model.

Keep the source dataset and model configuration within Power BI Desktop rather than adding credentials or secrets to the repository.

## Screenshots

### Executive Overview

![Executive Overview](Overview.png)

### Sales

![Sales](Sales.png)

### Customers

![Customers](Customers.png)

### Delivery

![Delivery](Delivery.png)

### Payments

![Payments](Payment.png)

### Insights and Recommendations

![Insights and Recommendations](Insights%20and%20Recommendations.png)

### Data Model

![Data Model](Models.png)

## API Documentation

This project has no REST, GraphQL, or application programming API. Its public interface is the interactive Power BI report. Calculation definitions are documented in [DAX_Formulas.md](DAX_Formulas.md).

## Testing

There is no automated test suite in this repository. For report validation:

1. Open the PBIX file in Power BI Desktop.
2. Refresh the data model and verify that no transformation or relationship errors appear.
3. Confirm that filters on date, state, category, and seller update the visuals consistently.
4. Verify that canceled orders are excluded from sales, payment, and order measures.
5. Validate key totals against the underlying Olist source data.
6. Check that RFM values and segment relationships contain no unexpected blank keys.
7. Review all report pages at 1920 x 1080 and alternate supported screen sizes.

Example validation areas:

```text
Total Sales
Total Orders
Late Delivery %
Repeat Customer %
Payment Mix %
RFM segment counts
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the fork, branch, commit, pull request, and documentation workflow.

## License

This project is licensed under the [MIT License](LICENSE).

## Author / Contact

- **Author:** [gautamthakur09](https://github.com/gautamthakur09)
- **Repository:** [gautamthakur09/Ecommerce_Customer_Analytics](https://github.com/gautamthakur09/Ecommerce_Customer_Analytics)

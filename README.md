[README (3).md](https://github.com/user-attachments/files/36654365/README.3.md)
# Stock Returns & Volatility Analyzer

A Python and Pandas project that analyses three years of daily prices for four large Indian stocks against the Nifty 50. It measures return, risk and diversification, then exports the results to Excel, charts and a PowerPoint report.

## What it does
- Downloads adjusted close prices from Yahoo Finance (`yfinance`) for RELIANCE, TCS, HDFCBANK and INFY, with the Nifty 50 as the benchmark
- Computes daily and cumulative returns, annualised return, annualised volatility, Sharpe ratio, maximum drawdown, 30-day rolling volatility, correlation and beta
- Saves four charts, an Excel workbook and a PowerPoint report
- Includes unit tests for returns, volatility and drawdown

## Results (22 Dec 2023 to 21 Dec 2026, 738 trading days)

| Symbol | Annual Return | Annual Volatility | Sharpe | Max Drawdown | Beta |
|---|---|---|---|---|---|
| RELIANCE | -0.8% | 22.5% | -0.33 | -27.2% | 1.10 |
| TCS | -10.2% | 24.9% | -0.67 | -53.4% | 0.75 |
| HDFCBANK | 2.5% | 21.1% | -0.19 | -31.7% | 1.08 |
| INFY | -7.1% | 27.4% | -0.50 | -48.2% | 0.85 |
| NIFTY 50 | 6.5% | 13.7% | 0.00 | -15.8% | 1.00 |

Key observations:
- All four stocks returned less than the Nifty 50 over this period.
- TCS had the deepest fall, 53.4% from peak to low.
- TCS and Infosys moved closely together (correlation 0.75), so holding both adds little diversification.
- The index is less volatile than every single stock, which shows the benefit of diversification.

## How to run
1. Open `Stock_Returns_Volatility_Analyzer.ipynb` in Google Colab
2. Click Runtime, then Run all

## Metric definitions
- **Annualised return:** yearly growth rate implied by the full period
- **Annualised volatility:** standard deviation of daily returns x sqrt(252)
- **Sharpe ratio:** (annual return - risk-free rate) / annual volatility
- **Maximum drawdown:** largest fall from a previous peak
- **Beta:** sensitivity of a stock to Nifty 50 moves
- **Correlation:** how closely two stocks move together

## Assumptions and limitations
- Risk-free rate fixed at 6.5% a year
- 252 trading days per year
- Past performance does not predict future results
- This is an educational analysis, not investment advice

## Tech
Python, Pandas, NumPy, Matplotlib, yfinance, openpyxl, python-pptx

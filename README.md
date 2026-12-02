# STI vs S&P 500 in 2026: Who Is Carrying the Index? Also who is the deadweight?

Compares the year-to-date price return of the Straits Times Index (STI)
and the S&P 500 from 31 Dec 2025 to 20 Oct 2026, and shows which stocks
contributed most to each index.

## Result
- STI: +16.20% (SGD), S&P 500: +12.35% (USD), a 3.85 point lead for the STI
- DBS, OCBC and UOB account for about 90% of the STI's gain
- The S&P 500's top 5 stocks account for about 42% of its gain

## How it was built
1. `download_data.py` downloads prices from Yahoo Finance (yfinance) and the
   S&P 500 list from Wikipedia, then calculates returns and contributions.
2. The CSVs were loaded into Microsoft Fabric and the dashboard built in Power BI.

## Method and limitations
- Price return only (dividends excluded), local currency
- Weights estimated from market cap, so contributions are approximate
- Constituents are as of the download date
- Dashboard: see the screenshots and PDF in this repository

## BI Visualization Screenshots
## STI Top 5 Performing Stocks
<img width="1470" height="919" alt="STI TOP 5" src="https://github.com/user-attachments/assets/042c11b5-d7a6-415e-a82c-41a23a479cee" />

## STI Deadweight
<img width="1470" height="919" alt="STI Deadweight" src="https://github.com/user-attachments/assets/f585f7f7-b391-4cc5-b898-8a3748247091" />

## S&P 500 Top 5 Performing Stocks
<img width="1470" height="919" alt="S P500 TOP 5" src="https://github.com/user-attachments/assets/9031c007-708e-4211-aa96-9dd7135af1f4" />

## S&P 500 Deadweight
<img width="1470" height="919" alt="S P500 Deadweight" src="https://github.com/user-attachments/assets/55c54e15-181e-49f3-8f63-1169c7e10bb5" />


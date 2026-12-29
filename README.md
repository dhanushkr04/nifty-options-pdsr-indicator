# NIFTY Options Support & Resistance Indicator

A TradingView indicator built using Pine Script v6 that calculates support and resistance levels for NIFTY options using previous trading-session option closing prices.

## Features

- Automatic NIFTY option contract detection.
- Identifies CE/PE type, strike price and expiry.
- Calculates three support levels (S1, S2, S3).
- Calculates three resistance levels (R1, R2, R3).
- Uses matching expiry contracts for all calculations.
- Calculates a live average (AVG) using the current strike's CE and PE prices.
- Displays seven horizontal levels on the chart.
- Automatically recalculates support and resistance for the next trading session.
- Includes a status dashboard.

## Calculation Method

### Support

- S1 = (CE(K+100) + PE(K-100)) / 2
- S2 = (CE(K+200) + PE(K-200)) / 2
- S3 = (CE(K+300) + PE(K-300)) / 2

### Resistance

- R1 = (PE(K+100) + CE(K-100)) / 2
- R2 = (PE(K+200) + CE(K-200)) / 2
- R3 = (PE(K+300) + CE(K-300)) / 2

### Average Price

AVG = (Current Strike CE LTP + Current Strike PE LTP) / 2

Here, K represents the strike price of the option chart currently open.

## Technology

- TradingView
- Pine Script v6
- NIFTY Options Market Data

## Installation

1. Open TradingView.
2. Open Pine Editor.
3. Copy the `.pine` script into the editor.
4. Save and add the indicator to a NIFTY CE or PE chart.

## Important Notes

- The indicator requires valid option symbols and available historical data.
- Live AVG updates depend on the TradingView market-data feed.
- The indicator is an analytical tool, not a trading recommendation.
- Validate calculations and data availability before using the levels in live trading.

## Disclaimer

This project is for educational and research purposes only. It does not provide investment advice or guarantee trading profits.

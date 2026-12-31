# Stock-Price-Analyzer
A Python tool that shows a stock's current price and daily change, then plots its closing price with 7-day and 30-day moving averages using Yahoo Finance data.


# 📈 Stock Price Analyzer

A menu-style Python program that fetches stock data from Yahoo Finance
and visualizes price trends.

## Overview
Stock Price Analyzer is a Python program that fetches stock market data 
from Yahoo Finance and turns it into a quick summary and an easy-to-read 
price chart. You enter a stock symbol, see the latest available price, 
then choose a date range to explore how the price has moved over time. 
It works with stocks listed on Yahoo Finance, including NSE (`.NS`), 
BSE (`.BO`) and US stocks.

## Features
- Look up any stock by its Yahoo Finance symbol
- View company name, current price and currency
- See the change from the previous close (value and %)
- Download daily price history for a date range you choose
- Plot closing price with 7-day and 30-day moving averages
- Analyze several stocks in one session (type `Quit` to exit)

## How It Works
1. Enter a stock symbol, such as `HDFCBANK.NS` or `AAPL`.
2. The program displays the company name, current price, currency and 
   change from the previous close, in both value and percentage.
3. Enter a start date and an end date in `yyyy-mm-dd` format.
4. It downloads the daily price data for that period.
5. It calculates the 7-day and 30-day moving averages and plots them 
   alongside the closing price.
6. Enter another symbol to continue, or type `Quit` to exit.

## Understanding the Chart
- **Daily Price:** the closing price for each trading day.
- **7 Day MA:** the average of the last 7 trading days, which follows 
  short-term movement closely.
- **30 Day MA:** the average of the last 30 trading days, which gives a 
  smoother view of the longer trend.

Comparing the three lines helps you see whether recent prices are above 
or below their average levels.

## Technologies Used
- **Python** for the program logic
- **yfinance** for stock data
- **pandas** for data handling and moving averages
- **Matplotlib** for the chart
- **NumPy** and **Seaborn**, imported for future enhancements
- **Jupyter Notebook** as the development environment

## Installation
```bash
pip install yfinance pandas numpy matplotlib seaborn notebook
```

## Usage
Open the notebook, run all cells and follow the prompts:

```
Enter the stock symbol (or 'Quit' to exit): HDFCBANK.NS
Enter the start date (yyyy-mm-dd): 2024-07-01
Enter the end date (yyyy-mm-dd): 2026-06-13
```

Use `.NS` for NSE stocks and `.BO` for BSE stocks. US stocks need no
suffix (e.g. `AAPL`).



## Sample Output
![HDFC Bank price chart](chart.png)

## What I Learned
This project gave me practice in retrieving live data from an external 
source, working with time-series data, calculating moving averages, 
handling user input and errors, and visualizing results.

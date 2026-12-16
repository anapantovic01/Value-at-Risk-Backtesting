# Value-at-Risk Backtesting

## Overview

This project investigates the quality of interval forecasts using Christoffersen's (1998) framework, with a particular focus on the evaluation of Value-at-Risk (VaR) models.

The aim is to compare different approaches to market risk estimation and examine the impact of distributional assumptions and changing market volatility on the accuracy of VaR forecasts.

## Dataset

The empirical analysis is based on daily closing prices of the S&P 500 index from 2015 to 2025, obtained from Yahoo Finance using the Python library `yfinance`.

The analysis includes 2,764 daily log returns, with 2,264 observations used for out-of-sample evaluation.

## Methodology

Five VaR models are considered:

- Historical Simulation
- EWMA with Normal distribution
- EWMA with Student's t-distribution
- GARCH(1,1) with Normal distribution
- GARCH(1,1) with Student's t-distribution

One-day VaR forecasts are estimated at 95% and 99% confidence levels using a rolling window of 500 trading days.

Model performance is evaluated using:

- Kupiec's Unconditional Coverage Test
- Christoffersen's Independence Test
- Conditional Coverage Test

Special attention is given to model performance during the COVID-19 market crisis.

## Key Findings

- At the 95% confidence level, EWMA with Normal distribution was the only model to pass all three backtesting tests.
- At the 99% confidence level, none of the considered models satisfied all backtesting criteria.
- Student's t-distribution improved VaR calibration at the 99% confidence level but worsened the results at the 95% confidence level.
- Historical Simulation demonstrated the importance of evaluating both the frequency and independence of VaR exceedances.

The results highlight the importance of distributional assumptions, volatility dynamics and model recalibration in financial risk forecasting.

## Project Report

[Full project report (in Serbian)](VaR_Backtesting_Report.pdf)

## Authors

- Ana Pantović
- Anja Zdravković
- Marija Radovanović

**Faculty of Mathematics, University of Belgrade**

June 2026

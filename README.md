# ApolloQLabs Data

Static daily price data used by the free ApolloQLabs education app: https://thingscomeez83.github.io/apolloqlabs/

ApolloQLabs Data is the app's own daily price history for every U.S.-listed stock and ETF and the major U.S.
indexes (S&P 500, Dow Jones Industrial Average, Nasdaq Composite, Nasdaq-100, Russell 2000, VIX), going back as far
as each one has traded, plus the app's chart results for the latest session.

- `u/index.json`: every symbol with its name, kind, first and last date, and number of daily bars
- `h/<first letter>/<SYMBOL>.json.gz`: full daily history (open, high, low, close, volume; split-adjusted)
- `u/<first letter>/<SYMBOL>.json`: chart results for the latest session

Prices are collected from free public sources (Yahoo Finance chart data, with Nasdaq's public historical quotes as a
fallback) and refreshed each weekday evening after the U.S. close. Educational use only; not investment advice.
The files are published through GitHub Pages and are not kept in this repository's history.

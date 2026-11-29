# ApolloQLabs Data

Static chart files used by the free ApolloQLabs education app: https://thingscomeez83.github.io/apolloqlabs/

The site serves only what the app's charts display: for each U.S.-listed stock, ETF and major U.S. index, the
app's chart results for the latest session plus the short window of daily and weekly bars the chart draws.
It does not offer full price histories or bulk downloads.

- `u/index.json`: every symbol with its name, kind, first and last date, and number of daily bars
- `u/<first letter>/<SYMBOL>.json`: chart results for the latest session
- `c/<first letter>/<SYMBOL>.json.gz`: the chart's display window (about 21 months of daily bars and 6 years of weekly bars)

Refreshed each weekday evening after the U.S. close. Educational use only; not investment advice.
The files are published through GitHub Pages and are not kept in this repository's history.

# Binance Ticker Snapshot

Pulls 24-hour ticker statistics from the Binance API for a list of symbols and writes them to Excel: last, open, high and low price, price change and percent change, and volumes, for both the BTC and USDT pairs of each symbol.

## What it does

- Reads the symbol list from `CryptoTrading_symboles.xlsx` (column: `symbols`)
- For each symbol, queries the BTC and USDT pairs through the official Binance API client
- Collects lastPrice, openPrice, highPrice, lowPrice, priceChange, priceChangePercent, prevClosePrice, volume and quoteVolume
- Writes everything to `CryptoTrading_Trades.xlsx` (missing pairs are recorded as empty rows instead of failing the run)

## Tech stack

- Python 3
- python-binance (official API client)
- pandas and openpyxl for Excel input and output

## Requirements

- Python 3.8+
- A Binance account with an API key and secret (read-only permissions are enough)

## Setup

1. Install dependencies:

   ```
   pip install python-binance pandas openpyxl
   ```

2. Create a file named `CREDS.txt` in the same folder as `binance_api.py`, with your own keys:

   ```
   api_key = <your api key>
   secret_key = <your secret key>
   ```

   `CREDS.txt` is listed in `.gitignore`. Never commit real API keys to any repository.

3. Put your symbols in `CryptoTrading_symboles.xlsx`, one per row under a `symbols` column.

4. Run it:

   ```
   python binance_api.py
   ```

## Usage

Progress is printed per symbol (`Getting symbol X of Y`). The finished snapshot lands in `CryptoTrading_Trades.xlsx`.

## Tests

No automated tests. Output was verified against the Binance web UI.

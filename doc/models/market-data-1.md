
# Market Data 1

coin market data

## Structure

`MarketData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentPrice` | [`CurrentPrice1`](../../doc/models/current-price-1.md) | Optional | coin current price | CurrentPrice1 getCurrentPrice() | setCurrentPrice(CurrentPrice1 currentPrice) |
| `MarketCap` | [`MarketCap1`](../../doc/models/market-cap-1.md) | Optional | coin market cap | MarketCap1 getMarketCap() | setMarketCap(MarketCap1 marketCap) |
| `TotalVolume` | [`TotalVolume1`](../../doc/models/total-volume-1.md) | Optional | coin total volume | TotalVolume1 getTotalVolume() | setTotalVolume(TotalVolume1 totalVolume) |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "market_cap": {
    "btc": 8.62,
    "eur": 124.64,
    "usd": 238.7
  },
  "total_volume": {
    "btc": 7.04,
    "eur": 123.06,
    "usd": 18.88
  }
}
```


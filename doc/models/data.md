
# Data

## Structure

`Data`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Price` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin price in usd | Double getPrice() | setPrice(Double price) |
| `PriceBtc` | `String` | Optional | coin price in btc | String getPriceBtc() | setPriceBtc(String priceBtc) |
| `PriceChangePercentage24h` | [`PriceChangePercentage24h`](../../doc/models/price-change-percentage-24-h.md) | Optional | coin price change percentage in 24 hours | PriceChangePercentage24h getPriceChangePercentage24h() | setPriceChangePercentage24h(PriceChangePercentage24h priceChangePercentage24h) |
| `MarketCap` | `String` | Optional | coin market cap in usd | String getMarketCap() | setMarketCap(String marketCap) |
| `MarketCapBtc` | `String` | Optional | coin market cap in btc | String getMarketCapBtc() | setMarketCapBtc(String marketCapBtc) |
| `TotalVolume` | `String` | Optional | coin total volume in usd | String getTotalVolume() | setTotalVolume(String totalVolume) |
| `TotalVolumeBtc` | `String` | Optional | coin total volume in btc | String getTotalVolumeBtc() | setTotalVolumeBtc(String totalVolumeBtc) |
| `Sparkline` | `String` | Optional | coin sparkline image url | String getSparkline() | setSparkline(String sparkline) |
| `Content` | `String` | Optional | - | String getContent() | setContent(String content) |

## Example (as JSON)

```json
{
  "price": 171.88,
  "price_btc": "price_btc6",
  "price_change_percentage_24h": {
    "btc": 2.06,
    "usd": 23.86
  },
  "market_cap": "market_cap6",
  "market_cap_btc": "market_cap_btc8"
}
```


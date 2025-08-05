
# Data 2

## Structure

`Data2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MarketCap` | [`Double`](../../doc/models/precision-enum.md) | Optional | category market cap | Double getMarketCap() | setMarketCap(Double marketCap) |
| `MarketCapBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | category market cap in btc | Double getMarketCapBtc() | setMarketCapBtc(Double marketCapBtc) |
| `TotalVolume` | [`Double`](../../doc/models/precision-enum.md) | Optional | category total volume | Double getTotalVolume() | setTotalVolume(Double totalVolume) |
| `TotalVolumeBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | category total volume in btc | Double getTotalVolumeBtc() | setTotalVolumeBtc(Double totalVolumeBtc) |
| `MarketCapChangePercentage24h` | [`MarketCapChangePercentage24h`](../../doc/models/market-cap-change-percentage-24-h.md) | Optional | category market cap change percentage in 24 hours | MarketCapChangePercentage24h getMarketCapChangePercentage24h() | setMarketCapChangePercentage24h(MarketCapChangePercentage24h marketCapChangePercentage24h) |
| `Sparkline` | `String` | Optional | category sparkline image url | String getSparkline() | setSparkline(String sparkline) |

## Example (as JSON)

```json
{
  "market_cap": 185.84,
  "market_cap_btc": 23.48,
  "total_volume": 16.06,
  "total_volume_btc": 198.68,
  "market_cap_change_percentage_24h": {
    "btc": 91.94,
    "usd": 66.02
  }
}
```


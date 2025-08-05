
# Ticker 1

## Structure

`Ticker1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Base` | `String` | Optional | coin ticker base currency | String getBase() | setBase(String base) |
| `Target` | `String` | Optional | coin ticker target currency | String getTarget() | setTarget(String target) |
| `Market` | [`Market1`](../../doc/models/market-1.md) | Optional | coin ticker exchange | Market1 getMarket() | setMarket(Market1 market) |
| `Last` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker last price | Double getLast() | setLast(Double last) |
| `Volume` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker volume | Double getVolume() | setVolume(Double volume) |
| `CostToMoveUpUsd` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move up in usd | Double getCostToMoveUpUsd() | setCostToMoveUpUsd(Double costToMoveUpUsd) |
| `CostToMoveDownUsd` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker cost to move down in usd | Double getCostToMoveDownUsd() | setCostToMoveDownUsd(Double costToMoveDownUsd) |
| `ConvertedLast` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price | ConvertedLast getConvertedLast() | setConvertedLast(ConvertedLast convertedLast) |
| `ConvertedVolume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume | ConvertedVolume getConvertedVolume() | setConvertedVolume(ConvertedVolume convertedVolume) |
| `TrustScore` | `String` | Optional | coin ticker trust score | String getTrustScore() | setTrustScore(String trustScore) |
| `BidAskSpreadPercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage | Double getBidAskSpreadPercentage() | setBidAskSpreadPercentage(Double bidAskSpreadPercentage) |
| `Timestamp` | `String` | Optional | coin ticker timestamp | String getTimestamp() | setTimestamp(String timestamp) |
| `LastTradedAt` | `String` | Optional | coin ticker last traded timestamp | String getLastTradedAt() | setLastTradedAt(String lastTradedAt) |
| `LastFetchAt` | `String` | Optional | coin ticker last fetch timestamp | String getLastFetchAt() | setLastFetchAt(String lastFetchAt) |
| `IsAnomaly` | `Boolean` | Optional | coin ticker anomaly | Boolean getIsAnomaly() | setIsAnomaly(Boolean isAnomaly) |
| `IsStale` | `Boolean` | Optional | coin ticker stale | Boolean getIsStale() | setIsStale(Boolean isStale) |
| `TradeUrl` | `String` | Optional | coin ticker trade url | String getTradeUrl() | setTradeUrl(String tradeUrl) |
| `TokenInfoUrl` | `String` | Optional | coin ticker token info url | String getTokenInfoUrl() | setTokenInfoUrl(String tokenInfoUrl) |
| `CoinId` | `String` | Optional | coin ticker base currency coin ID | String getCoinId() | setCoinId(String coinId) |
| `TargetCoinId` | `String` | Optional | coin ticker target currency coin ID | String getTargetCoinId() | setTargetCoinId(String targetCoinId) |

## Example (as JSON)

```json
{
  "base": "base6",
  "target": "target2",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false,
    "logo": "logo6"
  },
  "last": 196.0,
  "volume": 195.86
}
```


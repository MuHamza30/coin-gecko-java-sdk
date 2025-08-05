
# Ticker

## Structure

`Ticker`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Base` | `String` | Optional | coin ticker base currency | String getBase() | setBase(String base) |
| `Target` | `String` | Optional | coin ticker target currency | String getTarget() | setTarget(String target) |
| `Market` | [`Market`](../../doc/models/market.md) | Optional | coin ticker exchange | Market getMarket() | setMarket(Market market) |
| `Last` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker last price | Double getLast() | setLast(Double last) |
| `Volume` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker volume | Double getVolume() | setVolume(Double volume) |
| `ConvertedLast` | [`ConvertedLast`](../../doc/models/converted-last.md) | Optional | coin ticker converted last price | ConvertedLast getConvertedLast() | setConvertedLast(ConvertedLast convertedLast) |
| `ConvertedVolume` | [`ConvertedVolume`](../../doc/models/converted-volume.md) | Optional | coin ticker converted volume | ConvertedVolume getConvertedVolume() | setConvertedVolume(ConvertedVolume convertedVolume) |
| `TrustScore` | `String` | Optional | coin ticker trust score | String getTrustScore() | setTrustScore(String trustScore) |
| `BidAskSpreadPercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin ticker bid ask spread percentage | Double getBidAskSpreadPercentage() | setBidAskSpreadPercentage(Double bidAskSpreadPercentage) |
| `Timestamp` | `LocalDateTime` | Optional | coin ticker timestamp | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `LastTradedAt` | `LocalDateTime` | Optional | coin ticker last traded timestamp | LocalDateTime getLastTradedAt() | setLastTradedAt(LocalDateTime lastTradedAt) |
| `LastFetchAt` | `LocalDateTime` | Optional | coin ticker last fetch timestamp | LocalDateTime getLastFetchAt() | setLastFetchAt(LocalDateTime lastFetchAt) |
| `IsAnomaly` | `Boolean` | Optional | coin ticker anomaly | Boolean getIsAnomaly() | setIsAnomaly(Boolean isAnomaly) |
| `IsStale` | `Boolean` | Optional | coin ticker stale | Boolean getIsStale() | setIsStale(Boolean isStale) |
| `TradeUrl` | `String` | Optional | coin ticker trade url | String getTradeUrl() | setTradeUrl(String tradeUrl) |
| `TokenInfoUrl` | `String` | Optional | coin ticker token info url | String getTokenInfoUrl() | setTokenInfoUrl(String tokenInfoUrl) |
| `CoinId` | `String` | Optional | coin ticker base currency coin ID | String getCoinId() | setCoinId(String coinId) |
| `TargetCoinId` | `String` | Optional | coin ticker target currency coin ID | String getTargetCoinId() | setTargetCoinId(String targetCoinId) |

## Example (as JSON)

```json
{
  "base": "base8",
  "target": "target0",
  "market": {
    "name": "name0",
    "identifier": "identifier2",
    "has_trading_incentive": false
  },
  "last": 234.22,
  "volume": 114.08
}
```


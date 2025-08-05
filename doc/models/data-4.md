
# Data 4

## Structure

`Data4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DefiMarketCap` | `String` | Optional | defi market cap | String getDefiMarketCap() | setDefiMarketCap(String defiMarketCap) |
| `EthMarketCap` | `String` | Optional | eth market cap | String getEthMarketCap() | setEthMarketCap(String ethMarketCap) |
| `DefiToEthRatio` | `String` | Optional | defi to eth ratio | String getDefiToEthRatio() | setDefiToEthRatio(String defiToEthRatio) |
| `TradingVolume24h` | `String` | Optional | defi trading volume in 24 hours | String getTradingVolume24h() | setTradingVolume24h(String tradingVolume24h) |
| `DefiDominance` | `String` | Optional | defi dominance | String getDefiDominance() | setDefiDominance(String defiDominance) |
| `TopCoinName` | `String` | Optional | defi top coin name | String getTopCoinName() | setTopCoinName(String topCoinName) |
| `TopCoinDefiDominance` | [`Double`](../../doc/models/precision-enum.md) | Optional | defi top coin dominance | Double getTopCoinDefiDominance() | setTopCoinDefiDominance(Double topCoinDefiDominance) |

## Example (as JSON)

```json
{
  "defi_market_cap": "defi_market_cap0",
  "eth_market_cap": "eth_market_cap4",
  "defi_to_eth_ratio": "defi_to_eth_ratio4",
  "trading_volume_24h": "trading_volume_24h6",
  "defi_dominance": "defi_dominance2"
}
```


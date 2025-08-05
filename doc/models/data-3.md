
# Data 3

## Structure

`Data3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ActiveCryptocurrencies` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of active cryptocurrencies | Double getActiveCryptocurrencies() | setActiveCryptocurrencies(Double activeCryptocurrencies) |
| `UpcomingIcos` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of upcoming icos | Double getUpcomingIcos() | setUpcomingIcos(Double upcomingIcos) |
| `OngoingIcos` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of ongoing icos | Double getOngoingIcos() | setOngoingIcos(Double ongoingIcos) |
| `EndedIcos` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of ended icos | Double getEndedIcos() | setEndedIcos(Double endedIcos) |
| `Markets` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of exchanges | Double getMarkets() | setMarkets(Double markets) |
| `TotalMarketCap` | [`TotalMarketCap`](../../doc/models/total-market-cap.md) | Optional | cryptocurrencies total market cap | TotalMarketCap getTotalMarketCap() | setTotalMarketCap(TotalMarketCap totalMarketCap) |
| `TotalVolume` | [`TotalVolume2`](../../doc/models/total-volume-2.md) | Optional | cryptocurrencies total volume | TotalVolume2 getTotalVolume() | setTotalVolume(TotalVolume2 totalVolume) |
| `MarketCapPercentage` | [`MarketCapPercentage`](../../doc/models/market-cap-percentage.md) | Optional | cryptocurrencies market cap percentage | MarketCapPercentage getMarketCapPercentage() | setMarketCapPercentage(MarketCapPercentage marketCapPercentage) |
| `MarketCapChangePercentage24hUsd` | [`Double`](../../doc/models/precision-enum.md) | Optional | cryptocurrencies market cap change percentage in 24 hours in usd | Double getMarketCapChangePercentage24hUsd() | setMarketCapChangePercentage24hUsd(Double marketCapChangePercentage24hUsd) |
| `UpdatedAt` | [`Double`](../../doc/models/precision-enum.md) | Optional | - | Double getUpdatedAt() | setUpdatedAt(Double updatedAt) |

## Example (as JSON)

```json
{
  "active_cryptocurrencies": 153.76,
  "upcoming_icos": 189.74,
  "ongoing_icos": 100.52,
  "ended_icos": 10.02,
  "markets": 128.96
}
```


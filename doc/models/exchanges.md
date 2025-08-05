
# Exchanges

## Structure

`Exchanges`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | exchange ID | String getId() | setId(String id) |
| `Name` | `String` | Optional | exchange name | String getName() | setName(String name) |
| `YearEstablished` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange established year | Double getYearEstablished() | setYearEstablished(Double yearEstablished) |
| `Country` | `String` | Optional | exchange country | String getCountry() | setCountry(String country) |
| `Description` | `String` | Optional | exchange description | String getDescription() | setDescription(String description) |
| `Url` | `String` | Optional | exchange website url | String getUrl() | setUrl(String url) |
| `Image` | `String` | Optional | exchange image url | String getImage() | setImage(String image) |
| `HasTradingIncentive` | `Boolean` | Optional | exchange trading incentive | Boolean getHasTradingIncentive() | setHasTradingIncentive(Boolean hasTradingIncentive) |
| `TrustScore` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange trust score | Double getTrustScore() | setTrustScore(Double trustScore) |
| `TrustScoreRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange trust score rank | Double getTrustScoreRank() | setTrustScoreRank(Double trustScoreRank) |
| `TradeVolume24hBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | exchange trade volume in BTC in 24 hours | Double getTradeVolume24hBtc() | setTradeVolume24hBtc(Double tradeVolume24hBtc) |

## Example (as JSON)

```json
{
  "id": "id6",
  "name": "name6",
  "year_established": 14.02,
  "country": "country0",
  "description": "description4"
}
```


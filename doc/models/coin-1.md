
# Coin 1

## Structure

`Coin1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `CoinId` | [`Double`](../../doc/models/precision-enum.md) | Optional | - | Double getCoinId() | setCoinId(Double coinId) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin market cap rank | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `Thumb` | `String` | Optional | coin thumb image url | String getThumb() | setThumb(String thumb) |
| `Small` | `String` | Optional | coin small image url | String getSmall() | setSmall(String small) |
| `Large` | `String` | Optional | coin large image url | String getLarge() | setLarge(String large) |
| `Slug` | `String` | Optional | coin web slug | String getSlug() | setSlug(String slug) |
| `PriceBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin price in btc | Double getPriceBtc() | setPriceBtc(Double priceBtc) |
| `Score` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin sequence in the list | Double getScore() | setScore(Double score) |
| `Data` | [`Data`](../../doc/models/data.md) | Optional | - | Data getData() | setData(Data data) |

## Example (as JSON)

```json
{
  "id": "id2",
  "coin_id": 226.78,
  "name": "name2",
  "symbol": "symbol4",
  "market_cap_rank": 163.22
}
```


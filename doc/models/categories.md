
# Categories

## Structure

`Categories`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | category ID | String getId() | setId(String id) |
| `Name` | `String` | Optional | category name | String getName() | setName(String name) |
| `MarketCap` | [`Double`](../../doc/models/precision-enum.md) | Optional | category market cap | Double getMarketCap() | setMarketCap(Double marketCap) |
| `MarketCapChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | category market cap change in 24 hours | Double getMarketCapChange24h() | setMarketCapChange24h(Double marketCapChange24h) |
| `Content` | `String` | Optional | category description | String getContent() | setContent(String content) |
| `Top3CoinsId` | `List<String>` | Optional | IDs of top 3 coins in the category | List<String> getTop3CoinsId() | setTop3CoinsId(List<String> top3CoinsId) |
| `Top3Coins` | `List<String>` | Optional | images of top 3 coins in the category | List<String> getTop3Coins() | setTop3Coins(List<String> top3Coins) |
| `Volume24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | category volume in 24 hours | Double getVolume24h() | setVolume24h(Double volume24h) |
| `UpdatedAt` | `String` | Optional | category last updated time | String getUpdatedAt() | setUpdatedAt(String updatedAt) |

## Example (as JSON)

```json
{
  "id": "id4",
  "name": "name4",
  "market_cap": 30.16,
  "market_cap_change_24h": 159.28,
  "content": "content8"
}
```


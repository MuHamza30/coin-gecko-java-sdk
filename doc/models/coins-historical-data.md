
# Coins Historical Data

## Structure

`CoinsHistoricalData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `Localization` | `Map<String, String>` | Optional | coin localization | Map<String, String> getLocalization() | setLocalization(Map<String, String> localization) |
| `Image` | [`Image1`](../../doc/models/image-1.md) | Optional | coin image url | Image1 getImage() | setImage(Image1 image) |
| `MarketData` | [`MarketData1`](../../doc/models/market-data-1.md) | Optional | coin market data | MarketData1 getMarketData() | setMarketData(MarketData1 marketData) |
| `CommunityData` | [`CommunityData1`](../../doc/models/community-data-1.md) | Optional | coin community data | CommunityData1 getCommunityData() | setCommunityData(CommunityData1 communityData) |
| `DeveloperData` | [`DeveloperData1`](../../doc/models/developer-data-1.md) | Optional | coin developer data | DeveloperData1 getDeveloperData() | setDeveloperData(DeveloperData1 developerData) |
| `PublicInterestStats` | [`PublicInterestStats`](../../doc/models/public-interest-stats.md) | Optional | coin public interest stats | PublicInterestStats getPublicInterestStats() | setPublicInterestStats(PublicInterestStats publicInterestStats) |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "localization": {
    "key0": "localization6",
    "key1": "localization7",
    "key2": "localization8"
  },
  "image": {
    "thumb": "thumb4",
    "small": "small0"
  }
}
```



# Coin

## Structure

`Coin`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `ApiSymbol` | `String` | Optional | coin api symbol | String getApiSymbol() | setApiSymbol(String apiSymbol) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin market cap rank | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `Thumb` | `String` | Optional | coin thumb image url | String getThumb() | setThumb(String thumb) |
| `Large` | `String` | Optional | coin large image url | String getLarge() | setLarge(String large) |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8",
  "api_symbol": "api_symbol6",
  "symbol": "symbol0",
  "market_cap_rank": 125.68
}
```


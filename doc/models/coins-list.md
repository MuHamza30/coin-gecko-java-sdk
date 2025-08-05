
# Coins List

## Structure

`CoinsList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `Platforms` | `Map<String, String>` | Optional | coin asset platform and contract address | Map<String, String> getPlatforms() | setPlatforms(Map<String, String> platforms) |

## Example (as JSON)

```json
{
  "id": "id6",
  "symbol": "symbol2",
  "name": "name6",
  "platforms": {
    "key0": "platforms1"
  }
}
```


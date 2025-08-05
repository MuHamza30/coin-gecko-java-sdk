
# Token

## Structure

`Token`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChainId` | [`Double`](../../doc/models/precision-enum.md) | Optional | chainlist's chain ID | Double getChainId() | setChainId(Double chainId) |
| `Address` | `String` | Optional | token contract address | String getAddress() | setAddress(String address) |
| `Name` | `String` | Optional | token name | String getName() | setName(String name) |
| `Symbol` | `String` | Optional | token symbol | String getSymbol() | setSymbol(String symbol) |
| `Decimals` | [`Double`](../../doc/models/precision-enum.md) | Optional | token decimals | Double getDecimals() | setDecimals(Double decimals) |
| `LogoURI` | `String` | Optional | token image url | String getLogoURI() | setLogoURI(String logoURI) |

## Example (as JSON)

```json
{
  "chainId": 191.0,
  "address": "address2",
  "name": "name6",
  "symbol": "symbol8",
  "decimals": 83.0
}
```


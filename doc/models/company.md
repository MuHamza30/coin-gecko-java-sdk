
# Company

## Structure

`Company`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | company name | String getName() | setName(String name) |
| `Symbol` | `String` | Optional | company symbol | String getSymbol() | setSymbol(String symbol) |
| `Country` | `String` | Optional | company incorporated country | String getCountry() | setCountry(String country) |
| `TotalHoldings` | [`Double`](../../doc/models/precision-enum.md) | Optional | total btc/eth holdings of company | Double getTotalHoldings() | setTotalHoldings(Double totalHoldings) |
| `TotalEntryValueUsd` | [`Double`](../../doc/models/precision-enum.md) | Optional | total entry value in usd | Double getTotalEntryValueUsd() | setTotalEntryValueUsd(Double totalEntryValueUsd) |
| `TotalCurrentValueUsd` | [`Double`](../../doc/models/precision-enum.md) | Optional | total current value of btc/eth holdings in usd | Double getTotalCurrentValueUsd() | setTotalCurrentValueUsd(Double totalCurrentValueUsd) |
| `PercentageOfTotalSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | percentage of total btc/eth supply | Double getPercentageOfTotalSupply() | setPercentageOfTotalSupply(Double percentageOfTotalSupply) |

## Example (as JSON)

```json
{
  "name": "name2",
  "symbol": "symbol4",
  "country": "country6",
  "total_holdings": 179.52,
  "total_entry_value_usd": 219.38
}
```



# Market 1

coin ticker exchange

## Structure

`Market1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | exchange name | String getName() | setName(String name) |
| `Identifier` | `String` | Required | exchange identifier | String getIdentifier() | setIdentifier(String identifier) |
| `HasTradingIncentive` | `boolean` | Required | exchange trading incentive | boolean getHasTradingIncentive() | setHasTradingIncentive(boolean hasTradingIncentive) |
| `Logo` | `String` | Optional | exchange image url | String getLogo() | setLogo(String logo) |

## Example (as JSON)

```json
{
  "name": "name8",
  "identifier": "identifier4",
  "has_trading_incentive": false,
  "logo": "logo4"
}
```


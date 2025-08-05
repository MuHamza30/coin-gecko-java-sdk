
# Coins Market Chart Range

## Structure

`CoinsMarketChartRange`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Prices` | [`List<List<Double>>`](../../doc/models/precision-enum.md) | Optional | - | List<List<Double>> getPrices() | setPrices(List<List<Double>> prices) |
| `MarketCaps` | [`List<List<Double>>`](../../doc/models/precision-enum.md) | Optional | - | List<List<Double>> getMarketCaps() | setMarketCaps(List<List<Double>> marketCaps) |
| `TotalVolumes` | [`List<List<Double>>`](../../doc/models/precision-enum.md) | Optional | - | List<List<Double>> getTotalVolumes() | setTotalVolumes(List<List<Double>> totalVolumes) |

## Example (as JSON)

```json
{
  "prices": [
    [
      1704067241331.0,
      42261.0406175669
    ],
    [
      1704070847420.0,
      42493.2764087546
    ],
    [
      1704074443652.0,
      42654.0731066594
    ]
  ],
  "market_caps": [
    [
      1704067241331.0,
      827596236151.196
    ],
    [
      1704070847420.0,
      831531023621.411
    ],
    [
      1704074443652.0,
      835499399014.932
    ]
  ],
  "total_volumes": [
    [
      1704067241331.0,
      14305769170.9498
    ],
    [
      1704070847420.0,
      14130205376.1709
    ],
    [
      1704074443652.0,
      13697382902.2424
    ]
  ]
}
```



# Coins Market Chart

## Structure

`CoinsMarketChart`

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
      1711843200000.0,
      69702.3087473573
    ],
    [
      1711929600000.0,
      71246.9514406015
    ],
    [
      1711983682000.0,
      68887.7495158568
    ]
  ],
  "market_caps": [
    [
      1711843200000.0,
      1370247487960.09
    ],
    [
      1711929600000.0,
      1401370211582.37
    ],
    [
      1711983682000.0,
      1355701979725.16
    ]
  ],
  "total_volumes": [
    [
      1711843200000.0,
      16408802301.8374
    ],
    [
      1711929600000.0,
      19723005998.215
    ],
    [
      1711983682000.0,
      30137418199.6431
    ]
  ]
}
```


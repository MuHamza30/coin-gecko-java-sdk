
# Derivatives Exchanges ID

## Structure

`DerivativesExchangesID`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | derivatives exchange name | String getName() | setName(String name) |
| `OpenInterestBtc` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC | Double getOpenInterestBtc() | setOpenInterestBtc(Double openInterestBtc) |
| `TradeVolume24hBtc` | `String` | Optional | derivatives exchange trade volume in BTC in 24 hours | String getTradeVolume24hBtc() | setTradeVolume24hBtc(String tradeVolume24hBtc) |
| `NumberOfPerpetualPairs` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange | Double getNumberOfPerpetualPairs() | setNumberOfPerpetualPairs(Double numberOfPerpetualPairs) |
| `NumberOfFuturesPairs` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange | Double getNumberOfFuturesPairs() | setNumberOfFuturesPairs(Double numberOfFuturesPairs) |
| `Image` | `String` | Optional | derivatives exchange image url | String getImage() | setImage(String image) |
| `YearEstablished` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year | Double getYearEstablished() | setYearEstablished(Double yearEstablished) |
| `Country` | `String` | Optional | derivatives exchange incorporated country | String getCountry() | setCountry(String country) |
| `Description` | `String` | Optional | derivatives exchange description | String getDescription() | setDescription(String description) |
| `Url` | `String` | Optional | derivatives exchange website url | String getUrl() | setUrl(String url) |
| `Tickers` | [`List<DerivativesTickersList>`](../../doc/models/derivatives-tickers-list.md) | Optional | - | List<DerivativesTickersList> getTickers() | setTickers(List<DerivativesTickersList> tickers) |

## Example (as JSON)

```json
{
  "name": "name8",
  "open_interest_btc": 35.98,
  "trade_volume_24h_btc": "trade_volume_24h_btc2",
  "number_of_perpetual_pairs": 113.24,
  "number_of_futures_pairs": 215.44
}
```


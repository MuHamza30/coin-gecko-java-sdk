
# Derivatives Tickers List

## Structure

`DerivativesTickersList`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Market` | `String` | Optional | derivative market name | String getMarket() | setMarket(String market) |
| `Symbol` | `String` | Optional | derivative ticker symbol | String getSymbol() | setSymbol(String symbol) |
| `IndexId` | `String` | Optional | derivative underlying asset | String getIndexId() | setIndexId(String indexId) |
| `Price` | `String` | Optional | derivative ticker price | String getPrice() | setPrice(String price) |
| `PricePercentageChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative ticker price percentage change in 24 hours | Double getPricePercentageChange24h() | setPricePercentageChange24h(Double pricePercentageChange24h) |
| `ContractType` | `String` | Optional | derivative contract type | String getContractType() | setContractType(String contractType) |
| `Index` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative underlying asset price | Double getIndex() | setIndex(Double index) |
| `Basis` | [`Double`](../../doc/models/precision-enum.md) | Optional | difference of derivative price and index price | Double getBasis() | setBasis(Double basis) |
| `Spread` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative bid ask spread | Double getSpread() | setSpread(Double spread) |
| `FundingRate` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative funding rate | Double getFundingRate() | setFundingRate(Double fundingRate) |
| `OpenInterest` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative open interest | Double getOpenInterest() | setOpenInterest(Double openInterest) |
| `Volume24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative volume in 24 hours | Double getVolume24h() | setVolume24h(Double volume24h) |
| `LastTradedAt` | [`Double`](../../doc/models/precision-enum.md) | Optional | derivative last updated time | Double getLastTradedAt() | setLastTradedAt(Double lastTradedAt) |
| `ExpiredAt` | `String` | Optional | - | String getExpiredAt() | setExpiredAt(String expiredAt) |

## Example (as JSON)

```json
{
  "market": "market4",
  "symbol": "symbol2",
  "index_id": "index_id8",
  "price": "price6",
  "price_percentage_change_24h": 145.4
}
```


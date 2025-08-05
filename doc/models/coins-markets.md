
# Coins Markets

## Structure

`CoinsMarkets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `Image` | `String` | Optional | coin image url | String getImage() | setImage(String image) |
| `CurrentPrice` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin current price in currency | Double getCurrentPrice() | setCurrentPrice(Double currentPrice) |
| `MarketCap` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin market cap in currency | Double getMarketCap() | setMarketCap(Double marketCap) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `FullyDilutedValuation` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin fully diluted valuation (fdv) in currency | Double getFullyDilutedValuation() | setFullyDilutedValuation(Double fullyDilutedValuation) |
| `TotalVolume` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin total trading volume in currency | Double getTotalVolume() | setTotalVolume(Double totalVolume) |
| `High24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price high in currency | Double getHigh24h() | setHigh24h(Double high24h) |
| `Low24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price low in currency | Double getLow24h() | setLow24h(Double low24h) |
| `PriceChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency | Double getPriceChange24h() | setPriceChange24h(Double priceChange24h) |
| `PriceChangePercentage24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage | Double getPriceChangePercentage24h() | setPriceChangePercentage24h(Double priceChangePercentage24h) |
| `MarketCapChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency | Double getMarketCapChange24h() | setMarketCapChange24h(Double marketCapChange24h) |
| `MarketCapChangePercentage24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage | Double getMarketCapChangePercentage24h() | setMarketCapChangePercentage24h(Double marketCapChangePercentage24h) |
| `CirculatingSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin circulating supply | Double getCirculatingSupply() | setCirculatingSupply(Double circulatingSupply) |
| `TotalSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin total supply | Double getTotalSupply() | setTotalSupply(Double totalSupply) |
| `MaxSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin max supply | Double getMaxSupply() | setMaxSupply(Double maxSupply) |
| `Ath` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) in currency | Double getAth() | setAth(Double ath) |
| `AthChangePercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) change in percentage | Double getAthChangePercentage() | setAthChangePercentage(Double athChangePercentage) |
| `AthDate` | `LocalDateTime` | Optional | coin all time high (ATH) date | LocalDateTime getAthDate() | setAthDate(LocalDateTime athDate) |
| `Atl` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) in currency | Double getAtl() | setAtl(Double atl) |
| `AtlChangePercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) change in percentage | Double getAtlChangePercentage() | setAtlChangePercentage(Double atlChangePercentage) |
| `AtlDate` | `LocalDateTime` | Optional | coin all time low (atl) date | LocalDateTime getAtlDate() | setAtlDate(LocalDateTime atlDate) |
| `Roi` | `String` | Optional | - | String getRoi() | setRoi(String roi) |
| `LastUpdated` | `LocalDateTime` | Optional | coin last updated timestamp | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "image": "image2",
  "current_price": 139.5
}
```


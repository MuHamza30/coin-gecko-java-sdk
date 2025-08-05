
# Market Data

coin market data

## Structure

`MarketData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentPrice` | [`CurrentPrice`](../../doc/models/current-price.md) | Optional | coin current price in currency | CurrentPrice getCurrentPrice() | setCurrentPrice(CurrentPrice currentPrice) |
| `TotalValueLocked` | [`Double`](../../doc/models/precision-enum.md) | Optional | total value locked | Double getTotalValueLocked() | setTotalValueLocked(Double totalValueLocked) |
| `McapToTvlRatio` | [`Double`](../../doc/models/precision-enum.md) | Optional | market cap to total value locked ratio | Double getMcapToTvlRatio() | setMcapToTvlRatio(Double mcapToTvlRatio) |
| `FdvToTvlRatio` | [`Double`](../../doc/models/precision-enum.md) | Optional | fully diluted valuation to total value locked ratio | Double getFdvToTvlRatio() | setFdvToTvlRatio(Double fdvToTvlRatio) |
| `Roi` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin return on investment | Double getRoi() | setRoi(Double roi) |
| `Ath` | [`Ath`](../../doc/models/ath.md) | Optional | coin all time high (ATH) in currency | Ath getAth() | setAth(Ath ath) |
| `AthChangePercentage` | [`AthChangePercentage`](../../doc/models/ath-change-percentage.md) | Optional | coin all time high (ATH) change in percentage | AthChangePercentage getAthChangePercentage() | setAthChangePercentage(AthChangePercentage athChangePercentage) |
| `AthDate` | [`AthDate`](../../doc/models/ath-date.md) | Optional | coin all time high (ATH) date | AthDate getAthDate() | setAthDate(AthDate athDate) |
| `Atl` | [`Atl`](../../doc/models/atl.md) | Optional | coin all time low (atl) in currency | Atl getAtl() | setAtl(Atl atl) |
| `AtlChangePercentage` | [`AtlChangePercentage`](../../doc/models/atl-change-percentage.md) | Optional | coin all time low (atl) change in percentage | AtlChangePercentage getAtlChangePercentage() | setAtlChangePercentage(AtlChangePercentage atlChangePercentage) |
| `AtlDate` | [`AtlDate`](../../doc/models/atl-date.md) | Optional | coin all time low (atl) date | AtlDate getAtlDate() | setAtlDate(AtlDate atlDate) |
| `MarketCap` | [`MarketCap`](../../doc/models/market-cap.md) | Optional | coin market cap in currency | MarketCap getMarketCap() | setMarketCap(MarketCap marketCap) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `FullyDilutedValuation` | [`FullyDilutedValuation`](../../doc/models/fully-diluted-valuation.md) | Optional | coin fully diluted valuation (fdv) in currency | FullyDilutedValuation getFullyDilutedValuation() | setFullyDilutedValuation(FullyDilutedValuation fullyDilutedValuation) |
| `MarketCapFdvRatio` | [`Double`](../../doc/models/precision-enum.md) | Optional | market cap to fully diluted valuation ratio | Double getMarketCapFdvRatio() | setMarketCapFdvRatio(Double marketCapFdvRatio) |
| `TotalVolume` | [`TotalVolume`](../../doc/models/total-volume.md) | Optional | coin total trading volume in currency | TotalVolume getTotalVolume() | setTotalVolume(TotalVolume totalVolume) |
| `High24h` | [`High24h`](../../doc/models/high-24-h.md) | Optional | coin 24hr price high in currency | High24h getHigh24h() | setHigh24h(High24h high24h) |
| `Low24h` | [`Low24h`](../../doc/models/low-24-h.md) | Optional | coin 24hr price low in currency | Low24h getLow24h() | setLow24h(Low24h low24h) |
| `PriceChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency | Double getPriceChange24h() | setPriceChange24h(Double priceChange24h) |
| `PriceChangePercentage24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage | Double getPriceChangePercentage24h() | setPriceChangePercentage24h(Double priceChangePercentage24h) |
| `PriceChangePercentage7d` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 7d price change in percentage | Double getPriceChangePercentage7d() | setPriceChangePercentage7d(Double priceChangePercentage7d) |
| `PriceChangePercentage14d` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 14d price change in percentage | Double getPriceChangePercentage14d() | setPriceChangePercentage14d(Double priceChangePercentage14d) |
| `PriceChangePercentage30d` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 30d price change in percentage | Double getPriceChangePercentage30d() | setPriceChangePercentage30d(Double priceChangePercentage30d) |
| `PriceChangePercentage60d` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 60d price change in percentage | Double getPriceChangePercentage60d() | setPriceChangePercentage60d(Double priceChangePercentage60d) |
| `PriceChangePercentage200d` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 200d price change in percentage | Double getPriceChangePercentage200d() | setPriceChangePercentage200d(Double priceChangePercentage200d) |
| `PriceChangePercentage1y` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 1y price change in percentage | Double getPriceChangePercentage1y() | setPriceChangePercentage1y(Double priceChangePercentage1y) |
| `MarketCapChange24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency | Double getMarketCapChange24h() | setMarketCapChange24h(Double marketCapChange24h) |
| `MarketCapChangePercentage24h` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage | Double getMarketCapChangePercentage24h() | setMarketCapChangePercentage24h(Double marketCapChangePercentage24h) |
| `PriceChangePercentage1hInCurrency` | [`PriceChangePercentage1hInCurrency`](../../doc/models/price-change-percentage-1-h-in-currency.md) | Optional | coin 1h price change in currency | PriceChangePercentage1hInCurrency getPriceChangePercentage1hInCurrency() | setPriceChangePercentage1hInCurrency(PriceChangePercentage1hInCurrency priceChangePercentage1hInCurrency) |
| `PriceChangePercentage24hInCurrency` | [`PriceChangePercentage24hInCurrency`](../../doc/models/price-change-percentage-24-h-in-currency.md) | Optional | coin 24hr price change in currency | PriceChangePercentage24hInCurrency getPriceChangePercentage24hInCurrency() | setPriceChangePercentage24hInCurrency(PriceChangePercentage24hInCurrency priceChangePercentage24hInCurrency) |
| `PriceChangePercentage7dInCurrency` | [`PriceChangePercentage7dInCurrency`](../../doc/models/price-change-percentage-7-d-in-currency.md) | Optional | coin 7d price change in currency | PriceChangePercentage7dInCurrency getPriceChangePercentage7dInCurrency() | setPriceChangePercentage7dInCurrency(PriceChangePercentage7dInCurrency priceChangePercentage7dInCurrency) |
| `PriceChangePercentage14dInCurrency` | [`PriceChangePercentage14dInCurrency`](../../doc/models/price-change-percentage-14-d-in-currency.md) | Optional | coin 14d price change in currency | PriceChangePercentage14dInCurrency getPriceChangePercentage14dInCurrency() | setPriceChangePercentage14dInCurrency(PriceChangePercentage14dInCurrency priceChangePercentage14dInCurrency) |
| `PriceChangePercentage30dInCurrency` | [`PriceChangePercentage30dInCurrency`](../../doc/models/price-change-percentage-30-d-in-currency.md) | Optional | coin 30d price change in currency | PriceChangePercentage30dInCurrency getPriceChangePercentage30dInCurrency() | setPriceChangePercentage30dInCurrency(PriceChangePercentage30dInCurrency priceChangePercentage30dInCurrency) |
| `PriceChangePercentage60dInCurrency` | [`PriceChangePercentage60dInCurrency`](../../doc/models/price-change-percentage-60-d-in-currency.md) | Optional | coin 60d price change in currency | PriceChangePercentage60dInCurrency getPriceChangePercentage60dInCurrency() | setPriceChangePercentage60dInCurrency(PriceChangePercentage60dInCurrency priceChangePercentage60dInCurrency) |
| `PriceChangePercentage200dInCurrency` | [`PriceChangePercentage200dInCurrency`](../../doc/models/price-change-percentage-200-d-in-currency.md) | Optional | coin 200d price change in currency | PriceChangePercentage200dInCurrency getPriceChangePercentage200dInCurrency() | setPriceChangePercentage200dInCurrency(PriceChangePercentage200dInCurrency priceChangePercentage200dInCurrency) |
| `PriceChangePercentage1yInCurrency` | [`PriceChangePercentage1yInCurrency`](../../doc/models/price-change-percentage-1-y-in-currency.md) | Optional | coin 1y price change in currency | PriceChangePercentage1yInCurrency getPriceChangePercentage1yInCurrency() | setPriceChangePercentage1yInCurrency(PriceChangePercentage1yInCurrency priceChangePercentage1yInCurrency) |
| `MarketCapChange24hInCurrency` | [`MarketCapChange24hInCurrency`](../../doc/models/market-cap-change-24-h-in-currency.md) | Optional | coin 24hr market cap change in currency | MarketCapChange24hInCurrency getMarketCapChange24hInCurrency() | setMarketCapChange24hInCurrency(MarketCapChange24hInCurrency marketCapChange24hInCurrency) |
| `MarketCapChangePercentage24hInCurrency` | [`MarketCapChangePercentage24hInCurrency`](../../doc/models/market-cap-change-percentage-24-h-in-currency.md) | Optional | coin 24hr market cap change in percentage | MarketCapChangePercentage24hInCurrency getMarketCapChangePercentage24hInCurrency() | setMarketCapChangePercentage24hInCurrency(MarketCapChangePercentage24hInCurrency marketCapChangePercentage24hInCurrency) |
| `TotalSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin total supply | Double getTotalSupply() | setTotalSupply(Double totalSupply) |
| `MaxSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin max supply | Double getMaxSupply() | setMaxSupply(Double maxSupply) |
| `CirculatingSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin circulating supply | Double getCirculatingSupply() | setCirculatingSupply(Double circulatingSupply) |
| `LastUpdated` | `LocalDateTime` | Optional | coin market data last updated timestamp | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "total_value_locked": 93.72,
  "mcap_to_tvl_ratio": 192.88,
  "fdv_to_tvl_ratio": 159.98,
  "roi": 214.72
}
```


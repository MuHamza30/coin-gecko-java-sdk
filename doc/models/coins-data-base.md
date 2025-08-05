
# Coins Data Base

## Structure

`CoinsDataBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | coin ID | String getId() | setId(String id) |
| `Symbol` | `String` | Optional | coin symbol | String getSymbol() | setSymbol(String symbol) |
| `Name` | `String` | Optional | coin name | String getName() | setName(String name) |
| `WebSlug` | `String` | Optional | coin web slug | String getWebSlug() | setWebSlug(String webSlug) |
| `AssetPlatformId` | `String` | Optional | coin asset platform ID | String getAssetPlatformId() | setAssetPlatformId(String assetPlatformId) |
| `Platforms` | `Map<String, String>` | Optional | coin asset platform and contract address | Map<String, String> getPlatforms() | setPlatforms(Map<String, String> platforms) |
| `DetailPlatforms` | `Map<String, String>` | Optional | detailed coin asset platform and contract address | Map<String, String> getDetailPlatforms() | setDetailPlatforms(Map<String, String> detailPlatforms) |
| `BlockTimeInMinutes` | [`Double`](../../doc/models/precision-enum.md) | Optional | blockchain block time in minutes | Double getBlockTimeInMinutes() | setBlockTimeInMinutes(Double blockTimeInMinutes) |
| `HashingAlgorithm` | `String` | Optional | blockchain hashing algorithm | String getHashingAlgorithm() | setHashingAlgorithm(String hashingAlgorithm) |
| `Categories` | `List<String>` | Optional | coin categories | List<String> getCategories() | setCategories(List<String> categories) |
| `PreviewListing` | `Boolean` | Optional | preview listing coin | Boolean getPreviewListing() | setPreviewListing(Boolean previewListing) |
| `PublicNotice` | `String` | Optional | public notice | String getPublicNotice() | setPublicNotice(String publicNotice) |
| `AdditionalNotices` | `List<String>` | Optional | additional notices | List<String> getAdditionalNotices() | setAdditionalNotices(List<String> additionalNotices) |
| `Localization` | `Map<String, String>` | Optional | coin name localization | Map<String, String> getLocalization() | setLocalization(Map<String, String> localization) |
| `Description` | `Map<String, String>` | Optional | coin description | Map<String, String> getDescription() | setDescription(Map<String, String> description) |
| `Links` | [`Links`](../../doc/models/links.md) | Optional | links | Links getLinks() | setLinks(Links links) |
| `Image` | [`Image`](../../doc/models/image.md) | Optional | coin image url | Image getImage() | setImage(Image image) |
| `CountryOrigin` | `String` | Optional | coin country of origin | String getCountryOrigin() | setCountryOrigin(String countryOrigin) |
| `GenesisDate` | `LocalDateTime` | Optional | coin genesis date | LocalDateTime getGenesisDate() | setGenesisDate(LocalDateTime genesisDate) |
| `SentimentVotesUpPercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes up percentage | Double getSentimentVotesUpPercentage() | setSentimentVotesUpPercentage(Double sentimentVotesUpPercentage) |
| `SentimentVotesDownPercentage` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes down percentage | Double getSentimentVotesDownPercentage() | setSentimentVotesDownPercentage(Double sentimentVotesDownPercentage) |
| `WatchlistPortfolioUsers` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of users watching this coin in portfolio | Double getWatchlistPortfolioUsers() | setWatchlistPortfolioUsers(Double watchlistPortfolioUsers) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `MarketData` | [`MarketData`](../../doc/models/market-data.md) | Optional | coin market data | MarketData getMarketData() | setMarketData(MarketData marketData) |
| `CommunityData` | [`CommunityData`](../../doc/models/community-data.md) | Optional | coin community data | CommunityData getCommunityData() | setCommunityData(CommunityData communityData) |
| `DeveloperData` | [`DeveloperData`](../../doc/models/developer-data.md) | Optional | coin developer data | DeveloperData getDeveloperData() | setDeveloperData(DeveloperData developerData) |
| `StatusUpdates` | `List<String>` | Optional | coin status updates | List<String> getStatusUpdates() | setStatusUpdates(List<String> statusUpdates) |
| `LastUpdated` | `LocalDateTime` | Optional | coin last updated timestamp | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |
| `Tickers` | [`List<Ticker>`](../../doc/models/ticker.md) | Optional | coin tickers | List<Ticker> getTickers() | setTickers(List<Ticker> tickers) |

## Example (as JSON)

```json
{
  "id": "id0",
  "symbol": "symbol2",
  "name": "name0",
  "web_slug": "web_slug8",
  "asset_platform_id": "asset_platform_id2"
}
```


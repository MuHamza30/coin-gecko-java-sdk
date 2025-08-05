
# NFT Data

## Structure

`NFTData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | NFT collection ID | String getId() | setId(String id) |
| `ContractAddress` | `String` | Optional | NFT collection contract address | String getContractAddress() | setContractAddress(String contractAddress) |
| `AssetPlatformId` | `String` | Optional | NFT collection asset platform ID | String getAssetPlatformId() | setAssetPlatformId(String assetPlatformId) |
| `Name` | `String` | Optional | NFT collection name | String getName() | setName(String name) |
| `Symbol` | `String` | Optional | NFT collection symbol | String getSymbol() | setSymbol(String symbol) |
| `Image` | [`Image3`](../../doc/models/image-3.md) | Optional | NFT collection image url | Image3 getImage() | setImage(Image3 image) |
| `BannerImage` | [`BannerImage`](../../doc/models/banner-image.md) | Optional | NFT collection banner image url | BannerImage getBannerImage() | setBannerImage(BannerImage bannerImage) |
| `Description` | `String` | Optional | NFT collection description | String getDescription() | setDescription(String description) |
| `NativeCurrency` | `String` | Optional | NFT collection native currency | String getNativeCurrency() | setNativeCurrency(String nativeCurrency) |
| `NativeCurrencySymbol` | `String` | Optional | NFT collection native currency symbol | String getNativeCurrencySymbol() | setNativeCurrencySymbol(String nativeCurrencySymbol) |
| `MarketCapRank` | [`Double`](../../doc/models/precision-enum.md) | Optional | coin market cap rank | Double getMarketCapRank() | setMarketCapRank(Double marketCapRank) |
| `FloorPrice` | [`FloorPrice`](../../doc/models/floor-price.md) | Optional | NFT collection floor price | FloorPrice getFloorPrice() | setFloorPrice(FloorPrice floorPrice) |
| `MarketCap` | [`MarketCap2`](../../doc/models/market-cap-2.md) | Optional | NFT collection market cap | MarketCap2 getMarketCap() | setMarketCap(MarketCap2 marketCap) |
| `Volume24h` | [`Volume24h`](../../doc/models/volume-24-h.md) | Optional | NFT collection volume in 24 hours | Volume24h getVolume24h() | setVolume24h(Volume24h volume24h) |
| `FloorPriceInUsd24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in usd 24 hours percentage change | Double getFloorPriceInUsd24hPercentageChange() | setFloorPriceInUsd24hPercentageChange(Double floorPriceInUsd24hPercentageChange) |
| `FloorPrice24hPercentageChange` | [`FloorPrice24hPercentageChange`](../../doc/models/floor-price-24-h-percentage-change.md) | Optional | - | FloorPrice24hPercentageChange getFloorPrice24hPercentageChange() | setFloorPrice24hPercentageChange(FloorPrice24hPercentageChange floorPrice24hPercentageChange) |
| `MarketCap24hPercentageChange` | [`MarketCap24hPercentageChange`](../../doc/models/market-cap-24-h-percentage-change.md) | Optional | NFT collection market cap 24 hours percentage change | MarketCap24hPercentageChange getMarketCap24hPercentageChange() | setMarketCap24hPercentageChange(MarketCap24hPercentageChange marketCap24hPercentageChange) |
| `Volume24hPercentageChange` | [`Volume24hPercentageChange`](../../doc/models/volume-24-h-percentage-change.md) | Optional | NFT collection volume in 24 hours percentage change | Volume24hPercentageChange getVolume24hPercentageChange() | setVolume24hPercentageChange(Volume24hPercentageChange volume24hPercentageChange) |
| `NumberOfUniqueAddresses` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs | Double getNumberOfUniqueAddresses() | setNumberOfUniqueAddresses(Double numberOfUniqueAddresses) |
| `NumberOfUniqueAddresses24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs 24 hours percentage change | Double getNumberOfUniqueAddresses24hPercentageChange() | setNumberOfUniqueAddresses24hPercentageChange(Double numberOfUniqueAddresses24hPercentageChange) |
| `VolumeInUsd24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection volume in usd 24 hours percentage change | Double getVolumeInUsd24hPercentageChange() | setVolumeInUsd24hPercentageChange(Double volumeInUsd24hPercentageChange) |
| `TotalSupply` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection total supply | Double getTotalSupply() | setTotalSupply(Double totalSupply) |
| `OneDaySales` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales | Double getOneDaySales() | setOneDaySales(Double oneDaySales) |
| `OneDaySales24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales 24 hours percentage change | Double getOneDaySales24hPercentageChange() | setOneDaySales24hPercentageChange(Double oneDaySales24hPercentageChange) |
| `OneDayAverageSalePrice` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price | Double getOneDayAverageSalePrice() | setOneDayAverageSalePrice(Double oneDayAverageSalePrice) |
| `OneDayAverageSalePrice24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price 24 hours percentage change | Double getOneDayAverageSalePrice24hPercentageChange() | setOneDayAverageSalePrice24hPercentageChange(Double oneDayAverageSalePrice24hPercentageChange) |
| `Links` | [`Links1`](../../doc/models/links-1.md) | Optional | NFT collection links | Links1 getLinks() | setLinks(Links1 links) |
| `FloorPrice7dPercentageChange` | [`FloorPrice7dPercentageChange`](../../doc/models/floor-price-7-d-percentage-change.md) | Optional | NFT collection floor price 7 days percentage change | FloorPrice7dPercentageChange getFloorPrice7dPercentageChange() | setFloorPrice7dPercentageChange(FloorPrice7dPercentageChange floorPrice7dPercentageChange) |
| `FloorPrice14dPercentageChange` | [`FloorPrice14dPercentageChange`](../../doc/models/floor-price-14-d-percentage-change.md) | Optional | NFT collection floor price 14 days percentage change | FloorPrice14dPercentageChange getFloorPrice14dPercentageChange() | setFloorPrice14dPercentageChange(FloorPrice14dPercentageChange floorPrice14dPercentageChange) |
| `FloorPrice30dPercentageChange` | [`FloorPrice30dPercentageChange`](../../doc/models/floor-price-30-d-percentage-change.md) | Optional | NFT collection floor price 30 days percentage change | FloorPrice30dPercentageChange getFloorPrice30dPercentageChange() | setFloorPrice30dPercentageChange(FloorPrice30dPercentageChange floorPrice30dPercentageChange) |
| `FloorPrice60dPercentageChange` | [`FloorPrice60dPercentageChange`](../../doc/models/floor-price-60-d-percentage-change.md) | Optional | NFT collection floor price 60 days percentage change | FloorPrice60dPercentageChange getFloorPrice60dPercentageChange() | setFloorPrice60dPercentageChange(FloorPrice60dPercentageChange floorPrice60dPercentageChange) |
| `FloorPrice1yPercentageChange` | [`FloorPrice1yPercentageChange`](../../doc/models/floor-price-1-y-percentage-change.md) | Optional | NFT collection floor price 1 year percentage change | FloorPrice1yPercentageChange getFloorPrice1yPercentageChange() | setFloorPrice1yPercentageChange(FloorPrice1yPercentageChange floorPrice1yPercentageChange) |
| `Explorers` | [`List<Explorer>`](../../doc/models/explorer.md) | Optional | NFT collection block explorers links | List<Explorer> getExplorers() | setExplorers(List<Explorer> explorers) |
| `UserFavoritesCount` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection user favorites count | Double getUserFavoritesCount() | setUserFavoritesCount(Double userFavoritesCount) |
| `Ath` | [`Ath1`](../../doc/models/ath-1.md) | Optional | NFT collection all time highs | Ath1 getAth() | setAth(Ath1 ath) |
| `AthChangePercentage` | [`AthChangePercentage1`](../../doc/models/ath-change-percentage-1.md) | Optional | NFT collection all time highs change percentage | AthChangePercentage1 getAthChangePercentage() | setAthChangePercentage(AthChangePercentage1 athChangePercentage) |
| `AthDate` | [`AthDate1`](../../doc/models/ath-date-1.md) | Optional | NFT collection all time highs date | AthDate1 getAthDate() | setAthDate(AthDate1 athDate) |

## Example (as JSON)

```json
{
  "id": "id0",
  "contract_address": "contract_address4",
  "asset_platform_id": "asset_platform_id2",
  "name": "name0",
  "symbol": "symbol2"
}
```


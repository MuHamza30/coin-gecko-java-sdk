
# Nft 1

## Structure

`Nft1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | NFT collection ID | String getId() | setId(String id) |
| `Name` | `String` | Optional | NFT collection name | String getName() | setName(String name) |
| `Symbol` | `String` | Optional | NFT collection symbol | String getSymbol() | setSymbol(String symbol) |
| `Thumb` | `String` | Optional | NFT collection thumb image url | String getThumb() | setThumb(String thumb) |
| `NftContractId` | [`Double`](../../doc/models/precision-enum.md) | Optional | - | Double getNftContractId() | setNftContractId(Double nftContractId) |
| `NativeCurrencySymbol` | `String` | Optional | NFT collection native currency symbol | String getNativeCurrencySymbol() | setNativeCurrencySymbol(String nativeCurrencySymbol) |
| `FloorPriceInNativeCurrency` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in native currency | Double getFloorPriceInNativeCurrency() | setFloorPriceInNativeCurrency(Double floorPriceInNativeCurrency) |
| `FloorPrice24hPercentageChange` | [`Double`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price 24 hours percentage change | Double getFloorPrice24hPercentageChange() | setFloorPrice24hPercentageChange(Double floorPrice24hPercentageChange) |
| `Data` | [`Data1`](../../doc/models/data-1.md) | Optional | - | Data1 getData() | setData(Data1 data) |

## Example (as JSON)

```json
{
  "id": "id0",
  "name": "name0",
  "symbol": "symbol8",
  "thumb": "thumb8",
  "nft_contract_id": 180.2
}
```


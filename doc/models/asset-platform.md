
# Asset Platform

## Structure

`AssetPlatform`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | asset platform ID | String getId() | setId(String id) |
| `ChainIdentifier` | [`Double`](../../doc/models/precision-enum.md) | Optional | chainlist's chain ID | Double getChainIdentifier() | setChainIdentifier(Double chainIdentifier) |
| `Name` | `String` | Optional | chain name | String getName() | setName(String name) |
| `Shortname` | `String` | Optional | chain shortname | String getShortname() | setShortname(String shortname) |
| `NativeCoinId` | `String` | Optional | chain native coin ID | String getNativeCoinId() | setNativeCoinId(String nativeCoinId) |
| `Image` | [`Image2`](../../doc/models/image-2.md) | Optional | image of the asset platform | Image2 getImage() | setImage(Image2 image) |

## Example (as JSON)

```json
{
  "id": "id0",
  "chain_identifier": 99.22,
  "name": "name0",
  "shortname": "shortname6",
  "native_coin_id": "native_coin_id8"
}
```


# Asset Platforms

```java
AssetPlatformsController assetPlatformsController = client.getAssetPlatformsController();
```

## Class Name

`AssetPlatformsController`

## Methods

* [Asset-Platforms-List](../../doc/controllers/asset-platforms.md#asset-platforms-list)
* [Token-Lists](../../doc/controllers/asset-platforms.md#token-lists)


# Asset-Platforms-List

This endpoint allows you to **query all the asset platforms on CoinGecko**

```java
CompletableFuture<List<AssetPlatform>> assetPlatformsListAsync(
    final FilterEnum filter)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `filter` | [`FilterEnum`](../../doc/models/filter-enum.md) | Query, Optional | apply relevant filters to results |

## Response Type

[`List<AssetPlatform>`](../../doc/models/asset-platform.md)

## Example Usage

```java
assetPlatformsController.assetPlatformsListAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
[
  {
    "id": "polygon-pos",
    "chain_identifier": 137,
    "name": "Polygon POS",
    "shortname": "MATIC",
    "native_coin_id": "matic-network",
    "image": {
      "thumb": "https://coin-images.coingecko.com/asset_platforms/images/15/thumb/polygon_pos.png?1706606645",
      "small": "https://coin-images.coingecko.com/asset_platforms/images/15/small/polygon_pos.png?1706606645",
      "large": "https://coin-images.coingecko.com/asset_platforms/images/15/large/polygon_pos.png?1706606645"
    }
  }
]
```


# Token-Lists

This endpoint allows you to **get full list of tokens of a blockchain network (asset platform) that is supported by [Ethereum token list standard](https://tokenlists.org/)**

```java
CompletableFuture<TokenLists> tokenListsAsync(
    final String assetPlatformId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `String` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |

## Response Type

[`TokenLists`](../../doc/models/token-lists.md)

## Example Usage

```java
String assetPlatformId = "ethereum";

assetPlatformsController.tokenListsAsync(assetPlatformId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# NF Ts Beta

```java
NFTsBetaController nFTsBetaController = client.getNFTsBetaController();
```

## Class Name

`NFTsBetaController`

## Methods

* [Nfts-List](../../doc/controllers/nf-ts-beta.md#nfts-list)
* [Nfts-Id](../../doc/controllers/nf-ts-beta.md#nfts-id)
* [Nfts-Contract-Address](../../doc/controllers/nf-ts-beta.md#nfts-contract-address)


# Nfts-List

This endpoint allows you to **query all supported NFTs with ID, contract address, name, asset platform ID and symbol on CoinGecko**

```java
CompletableFuture<NFTList> nftsListAsync(
    final Order5Enum order,
    final Integer perPage,
    final Integer page)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order5Enum`](../../doc/models/order-5-enum.md) | Query, Optional | use this to sort the order of responses |
| `perPage` | `Integer` | Query, Optional | total results per page <br> Valid values: 1...250 |
| `page` | `Integer` | Query, Optional | page through results |

## Response Type

[`NFTList`](../../doc/models/nft-list.md)

## Example Usage

```java
nFTsBetaController.nftsListAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Nfts-Id

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection ID**

```java
CompletableFuture<NFTData> nftsIdAsync(
    final String id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | NFTs ID <br> *refers to [`/nfts/list`](/reference/nfts-list). |

## Response Type

[`NFTData`](../../doc/models/nft-data.md)

## Example Usage

```java
String id = "pudgy-penguins";

nFTsBetaController.nftsIdAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Nfts-Contract-Address

This endpoint allows you to **query all the NFT data (name, floor price, 24hr volume ...) based on the NFT collection contract address and respective asset platform**

```java
CompletableFuture<NFTData> nftsContractAddressAsync(
    final String assetPlatformId,
    final String contractAddress)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assetPlatformId` | `String` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `String` | Template, Required | the contract address of token |

## Response Type

[`NFTData`](../../doc/models/nft-data.md)

## Example Usage

```java
String assetPlatformId = "ethereum";
String contractAddress = "0xBd3531dA5CF5857e7CfAA92426877b022e612cf8";

nFTsBetaController.nftsContractAddressAsync(assetPlatformId, contractAddress).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


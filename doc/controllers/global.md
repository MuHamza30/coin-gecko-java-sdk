# Global

```java
GlobalController globalController = client.getGlobalController();
```

## Class Name

`GlobalController`

## Methods

* [Crypto-Global](../../doc/controllers/global.md#crypto-global)
* [Global-De Fi](../../doc/controllers/global.md#global-de-fi)


# Crypto-Global

This endpoint allows you **query cryptocurrency global data including active cryptocurrencies, markets, total crypto market cap and etc**

```java
CompletableFuture<Global> cryptoGlobalAsync()
```

## Response Type

[`Global`](../../doc/models/global.md)

## Example Usage

```java
globalController.cryptoGlobalAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Global-De Fi

This endpoint allows you **query top 100 cryptocurrency global decentralized finance (DeFi) data including DeFi market cap, trading volume**

```java
CompletableFuture<GlobalDeFi> globalDeFiAsync()
```

## Response Type

[`GlobalDeFi`](../../doc/models/global-de-fi.md)

## Example Usage

```java
globalController.globalDeFiAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


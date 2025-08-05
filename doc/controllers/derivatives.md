# Derivatives

```java
DerivativesController derivativesController = client.getDerivativesController();
```

## Class Name

`DerivativesController`

## Methods

* [Derivatives-Tickers](../../doc/controllers/derivatives.md#derivatives-tickers)
* [Derivatives-Exchanges](../../doc/controllers/derivatives.md#derivatives-exchanges)
* [Derivatives-Exchanges-Id](../../doc/controllers/derivatives.md#derivatives-exchanges-id)
* [Derivatives-Exchanges-List](../../doc/controllers/derivatives.md#derivatives-exchanges-list)


# Derivatives-Tickers

This endpoint allows you to **query all the tickers from derivatives exchanges on CoinGecko**

```java
CompletableFuture<DerivativesTickersList> derivativesTickersAsync()
```

## Response Type

[`DerivativesTickersList`](../../doc/models/derivatives-tickers-list.md)

## Example Usage

```java
derivativesController.derivativesTickersAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Derivatives-Exchanges

This endpoint allows you to **query all the derivatives exchanges with related data (ID, name, open interest, ...) on CoinGecko**

```java
CompletableFuture<DerivativesExchanges> derivativesExchangesAsync(
    final Order4Enum order,
    final Integer perPage,
    final Integer page)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order4Enum`](../../doc/models/order-4-enum.md) | Query, Optional | use this to sort the order of responses, default: open_interest_btc_desc |
| `perPage` | `Integer` | Query, Optional | total results per page |
| `page` | `Integer` | Query, Optional | page through results, default: 1 |

## Response Type

[`DerivativesExchanges`](../../doc/models/derivatives-exchanges.md)

## Example Usage

```java
derivativesController.derivativesExchangesAsync(null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Derivatives-Exchanges-Id

This endpoint allows you to **query the derivatives exchange’s related data (ID, name, open interest, ...) based on the exchanges’ ID**

```java
CompletableFuture<DerivativesExchangesID> derivativesExchangesIdAsync(
    final String id,
    final IncludeTickersEnum includeTickers)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | derivative exchange ID <br> *refers to [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `includeTickers` | [`IncludeTickersEnum`](../../doc/models/include-tickers-enum.md) | Query, Optional | include tickers data |

## Response Type

[`DerivativesExchangesID`](../../doc/models/derivatives-exchanges-id.md)

## Example Usage

```java
String id = "binance_futures";

derivativesController.derivativesExchangesIdAsync(id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Derivatives-Exchanges-List

This endpoint allows you to **query all the derivatives exchanges with ID and name on CoinGecko**

```java
CompletableFuture<DerivativesExchangesList> derivativesExchangesListAsync()
```

## Response Type

[`DerivativesExchangesList`](../../doc/models/derivatives-exchanges-list.md)

## Example Usage

```java
derivativesController.derivativesExchangesListAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


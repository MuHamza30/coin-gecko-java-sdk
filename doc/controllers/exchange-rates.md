# Exchange Rates

```java
ExchangeRatesController exchangeRatesController = client.getExchangeRatesController();
```

## Class Name

`ExchangeRatesController`


# Exchange-Rates

This endpoint allows you to **query BTC exchange rates with other currencies**

```java
CompletableFuture<ExchangeRates> exchangeRatesAsync()
```

## Response Type

[`ExchangeRates`](../../doc/models/exchange-rates.md)

## Example Usage

```java
exchangeRatesController.exchangeRatesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


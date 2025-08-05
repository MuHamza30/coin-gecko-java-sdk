# Contract

```java
ContractController contractController = client.getContractController();
```

## Class Name

`ContractController`

## Methods

* [Coins-Contract-Address](../../doc/controllers/contract.md#coins-contract-address)
* [Contract-Address-Market-Chart](../../doc/controllers/contract.md#contract-address-market-chart)
* [Contract-Address-Market-Chart-Range](../../doc/controllers/contract.md#contract-address-market-chart-range)


# Coins-Contract-Address

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on an asset platform and a particular token contract address**

```java
CompletableFuture<CoinsDataBase> coinsContractAddressAsync(
    final String id,
    final String contractAddress)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `String` | Template, Required | the contract address of token |

## Response Type

[`CoinsDataBase`](../../doc/models/coins-data-base.md)

## Example Usage

```java
String id = "ethereum";
String contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";

contractController.coinsContractAddressAsync(id, contractAddress).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Contract-Address-Market-Chart

This endpoint allows you to **get the historical chart data including time in UNIX, price, market cap and 24hr volume based on asset platform and particular token contract address**

```java
CompletableFuture<CoinsMarketChart> contractAddressMarketChartAsync(
    final String id,
    final String contractAddress,
    final String vsCurrency,
    final String days,
    final IntervalEnum interval,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `String` | Template, Required | the contract address of token |
| `vsCurrency` | `String` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `String` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChart`](../../doc/models/coins-market-chart.md)

## Example Usage

```java
String id = "ethereum";
String contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";
String vsCurrency = "usd";
String days = "1";

contractController.contractAddressMarketChartAsync(id, contractAddress, vsCurrency, days, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Contract-Address-Market-Chart-Range

This endpoint allows you to **get the historical chart data within certain time range in UNIX along with price, market cap and 24hr volume based on asset platform and particular token contract address**

```java
CompletableFuture<CoinsMarketChartRange> contractAddressMarketChartRangeAsync(
    final String id,
    final String contractAddress,
    final String vsCurrency,
    final int from,
    final int to,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `String` | Template, Required | the contract address of token |
| `vsCurrency` | `String` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```java
String id = "ethereum";
String contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";
String vsCurrency = "usd";
int from = 1711929600;
int to = 1712275200;

contractController.contractAddressMarketChartRangeAsync(id, contractAddress, vsCurrency, from, to, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


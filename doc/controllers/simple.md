# Simple

```java
SimpleController simpleController = client.getSimpleController();
```

## Class Name

`SimpleController`

## Methods

* [Simple-Price](../../doc/controllers/simple.md#simple-price)
* [Simple-Token-Price](../../doc/controllers/simple.md#simple-token-price)
* [Simple-Supported-Currencies](../../doc/controllers/simple.md#simple-supported-currencies)


# Simple-Price

This endpoint allows you to **query the prices of one or more coins by using their unique Coin API IDs**

```java
CompletableFuture<SimplePrice> simplePriceAsync(
    final String vsCurrencies,
    final String ids,
    final String names,
    final String symbols,
    final IncludeTokensEnum includeTokens,
    final Boolean includeMarketCap,
    final Boolean include24hrVol,
    final Boolean include24hrChange,
    final Boolean includeLastUpdatedAt,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrencies` | `String` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `String` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `String` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `String` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `includeMarketCap` | `Boolean` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `Boolean` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `Boolean` | Query, Optional | include 24hr change, default: false |
| `includeLastUpdatedAt` | `Boolean` | Query, Optional | include last updated price time in UNIX, default: false |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`SimplePrice`](../../doc/models/simple-price.md)

## Example Usage

```java
String vsCurrencies = "usd";
String ids = "bitcoin";
String names = "Bitcoin";
String symbols = "btc";

simpleController.simplePriceAsync(vsCurrencies, ids, names, symbols, null, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Simple-Token-Price

This endpoint allows you to **query one or more token prices using their token contract addresses**

```java
CompletableFuture<SimpleTokenPrice> simpleTokenPriceAsync(
    final String id,
    final String contractAddresses,
    final String vsCurrencies,
    final Boolean includeMarketCap,
    final Boolean include24hrVol,
    final Boolean include24hrChange,
    final Boolean includeLastUpdatedAt,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | asset platform's ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddresses` | `String` | Query, Required | the contract address of a token |
| `vsCurrencies` | `String` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `includeMarketCap` | `Boolean` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `Boolean` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `Boolean` | Query, Optional | include 24hr change <br> default: false |
| `includeLastUpdatedAt` | `Boolean` | Query, Optional | include last updated price time in UNIX , default: false |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`SimpleTokenPrice`](../../doc/models/simple-token-price.md)

## Example Usage

```java
String id = "ethereum";
String contractAddresses = "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599";
String vsCurrencies = "usd";

simpleController.simpleTokenPriceAsync(id, contractAddresses, vsCurrencies, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Simple-Supported-Currencies

This endpoint allows you to **query all the supported currencies on CoinGecko**

```java
CompletableFuture<List<String>> simpleSupportedCurrenciesAsync()
```

## Response Type

`List<String>`

## Example Usage

```java
simpleController.simpleSupportedCurrenciesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
[
  "btc",
  "eth",
  "ltc",
  "bch",
  "bnb",
  "eos",
  "xrp",
  "xlm",
  "link",
  "dot",
  "yfi",
  "usd",
  "aed",
  "ars",
  "aud",
  "bdt",
  "bhd",
  "bmd",
  "brl",
  "cad",
  "chf",
  "clp",
  "cny",
  "czk",
  "dkk",
  "eur",
  "gbp",
  "gel",
  "hkd",
  "huf",
  "idr",
  "ils",
  "inr",
  "jpy",
  "krw",
  "kwd",
  "lkr",
  "mmk",
  "mxn",
  "myr",
  "ngn",
  "nok",
  "nzd",
  "php",
  "pkr",
  "pln",
  "rub",
  "sar",
  "sek",
  "sgd",
  "thb",
  "try",
  "twd",
  "uah",
  "vef",
  "vnd",
  "zar",
  "xdr",
  "xag",
  "xau",
  "bits",
  "sats"
]
```


# Coins

```java
CoinsController coinsController = client.getCoinsController();
```

## Class Name

`CoinsController`

## Methods

* [Coins-List](../../doc/controllers/coins.md#coins-list)
* [Coins-Markets](../../doc/controllers/coins.md#coins-markets)
* [Coins-Id](../../doc/controllers/coins.md#coins-id)
* [Coins-Id-Tickers](../../doc/controllers/coins.md#coins-id-tickers)
* [Coins-Id-History](../../doc/controllers/coins.md#coins-id-history)
* [Coins-Id-Market-Chart](../../doc/controllers/coins.md#coins-id-market-chart)
* [Coins-Id-Market-Chart-Range](../../doc/controllers/coins.md#coins-id-market-chart-range)
* [Coins-Id-Ohlc](../../doc/controllers/coins.md#coins-id-ohlc)


# Coins-List

This endpoint allows you to **query all the supported coins on CoinGecko with coins ID, name and symbol**

```java
CompletableFuture<List<CoinsList>> coinsListAsync(
    final Boolean includePlatform)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `includePlatform` | `Boolean` | Query, Optional | include platform and token's contract addresses, default: false |

## Response Type

[`List<CoinsList>`](../../doc/models/coins-list.md)

## Example Usage

```java
coinsController.coinsListAsync(null).thenAccept(result -> {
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
    "id": "0chain",
    "symbol": "zcn",
    "name": "Zus",
    "platforms": {
      "ethereum": "0xb9ef770b6a5e12e45983c5d80545258aa38f3b78",
      "polygon-pos": "0x8bb30e0e67b11b978a5040144c410e1ccddcba30"
    }
  },
  {
    "id": "01coin",
    "symbol": "zoc",
    "name": "01coin",
    "platforms": {}
  }
]
```


# Coins-Markets

This endpoint allows you to **query all the supported coins with price, market cap, volume and market related data**

```java
CompletableFuture<CoinsMarkets> coinsMarketsAsync(
    final String vsCurrency,
    final String ids,
    final String names,
    final String symbols,
    final IncludeTokensEnum includeTokens,
    final String category,
    final OrderEnum order,
    final Integer perPage,
    final Integer page,
    final Boolean sparkline,
    final String priceChangePercentage,
    final LocaleEnum locale,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrency` | `String` | Query, Required | target currency of coins and market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `String` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `String` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `String` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `category` | `String` | Query, Optional | filter based on coins' category <br> *refers to [`/coins/categories/list`](/reference/coins-categories-list). |
| `order` | [`OrderEnum`](../../doc/models/order-enum.md) | Query, Optional | sort result by field, default: market_cap_desc |
| `perPage` | `Integer` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `Integer` | Query, Optional | page through results, default: 1 |
| `sparkline` | `Boolean` | Query, Optional | include sparkline 7 days data, default: false |
| `priceChangePercentage` | `String` | Query, Optional | include price change percentage timeframe, comma-separated if query more than 1 price change percentage timeframe <br> Valid values: 1h, 24h, 7d, 14d, 30d, 200d, 1y |
| `locale` | [`LocaleEnum`](../../doc/models/locale-enum.md) | Query, Optional | language background, default: en |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarkets`](../../doc/models/coins-markets.md)

## Example Usage

```java
String vsCurrency = "usd";
String ids = "bitcoin";
String names = "Bitcoin";
String symbols = "btc";
String category = "layer-1";
String priceChangePercentage = "1h";

coinsController.coinsMarketsAsync(vsCurrency, ids, names, symbols, null, category, null, null, null, null, priceChangePercentage, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on a particular coin ID**

```java
CompletableFuture<CoinsDataBase> coinsIdAsync(
    final String id,
    final Boolean localization,
    final Boolean tickers,
    final Boolean marketData,
    final Boolean communityData,
    final Boolean developerData,
    final Boolean sparkline,
    final DexPairFormatEnum dexPairFormat)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `localization` | `Boolean` | Query, Optional | include all the localized languages in the response, default: true |
| `tickers` | `Boolean` | Query, Optional | include tickers data, default: true |
| `marketData` | `Boolean` | Query, Optional | include market data, default: true |
| `communityData` | `Boolean` | Query, Optional | include community data, default: true |
| `developerData` | `Boolean` | Query, Optional | include developer data, default: true |
| `sparkline` | `Boolean` | Query, Optional | include sparkline 7 days data, default: false |
| `dexPairFormat` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`CoinsDataBase`](../../doc/models/coins-data-base.md)

## Example Usage

```java
String id = "bitcoin";

coinsController.coinsIdAsync(id, null, null, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id-Tickers

This endpoint allows you to **query the coin tickers on both centralized exchange (CEX) and decentralized exchange (DEX) based on a particular coin ID**

```java
CompletableFuture<CoinsTickers> coinsIdTickersAsync(
    final String id,
    final String exchangeIds,
    final Boolean includeExchangeLogo,
    final Integer page,
    final Order1Enum order,
    final Boolean depth,
    final DexPairFormatEnum dexPairFormat)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `exchangeIds` | `String` | Query, Optional | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `includeExchangeLogo` | `Boolean` | Query, Optional | include exchange logo, default: false |
| `page` | `Integer` | Query, Optional | page through results |
| `order` | [`Order1Enum`](../../doc/models/order-1-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `depth` | `Boolean` | Query, Optional | include 2% orderbook depth, ie. `cost_to_move_up_usd` and `cost_to_move_down_usd` <br> Default: false |
| `dexPairFormat` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`CoinsTickers`](../../doc/models/coins-tickers.md)

## Example Usage

```java
String id = "bitcoin";
String exchangeIds = "binance";

coinsController.coinsIdTickersAsync(id, exchangeIds, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id-History

This endpoint allows you to **query the historical data (price, market cap, 24hrs volume, ...) at a given date for a coin based on a particular coin ID**

```java
CompletableFuture<CoinsHistoricalData> coinsIdHistoryAsync(
    final String id,
    final String date,
    final Boolean localization)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `date` | `String` | Query, Required | the date of data snapshot <br> Format: `dd-mm-yyyy` |
| `localization` | `Boolean` | Query, Optional | include all the localized languages in response, default: true |

## Response Type

[`CoinsHistoricalData`](../../doc/models/coins-historical-data.md)

## Example Usage

```java
String id = "bitcoin";
String date = "30-12-2023";

coinsController.coinsIdHistoryAsync(id, date, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id-Market-Chart

This endpoint allows you to **get the historical chart data of a coin including time in UNIX, price, market cap and 24hr volume based on particular coin ID**

```java
CompletableFuture<CoinsMarketChart> coinsIdMarketChartAsync(
    final String id,
    final String vsCurrency,
    final String days,
    final IntervalEnum interval,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `String` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `String` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChart`](../../doc/models/coins-market-chart.md)

## Example Usage

```java
String id = "bitcoin";
String vsCurrency = "usd";
String days = "1";

coinsController.coinsIdMarketChartAsync(id, vsCurrency, days, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id-Market-Chart-Range

This endpoint allows you to **get the historical chart data of a coin within certain time range in UNIX along with price, market cap and 24hr volume based on particular coin ID**

```java
CompletableFuture<CoinsMarketChartRange> coinsIdMarketChartRangeAsync(
    final String id,
    final String vsCurrency,
    final int from,
    final int to,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `String` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`CoinsMarketChartRange`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```java
String id = "bitcoin";
String vsCurrency = "usd";
int from = 1711929600;
int to = 1712275200;

coinsController.coinsIdMarketChartRangeAsync(id, vsCurrency, from, to, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Id-Ohlc

This endpoint allows you to **get the OHLC chart (Open, High, Low, Close) of a coin based on particular coin ID**

```java
CompletableFuture<List<List<Double>>> coinsIdOhlcAsync(
    final String id,
    final String vsCurrency,
    final DaysEnum days,
    final PrecisionEnum precision)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `String` | Query, Required | target currency of price data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |
| `precision` | [`PrecisionEnum`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

`List<List<Double>>`

## Example Usage

```java
String id = "bitcoin";
String vsCurrency = "usd";
DaysEnum days = DaysEnum.ENUM_1;

coinsController.coinsIdOhlcAsync(id, vsCurrency, days, null).thenAccept(result -> {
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
  [
    1709395200000,
    61942,
    62211,
    61721,
    61845
  ],
  [
    1709409600000,
    61828,
    62139,
    61726,
    62139
  ],
  [
    1709424000000,
    62171,
    62210,
    61821,
    62068
  ]
]
```


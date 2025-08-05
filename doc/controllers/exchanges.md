# Exchanges

```java
ExchangesController exchangesController = client.getExchangesController();
```

## Class Name

`ExchangesController`

## Methods

* [Exchanges](../../doc/controllers/exchanges.md#exchanges)
* [Exchanges-List](../../doc/controllers/exchanges.md#exchanges-list)
* [Exchanges-Id](../../doc/controllers/exchanges.md#exchanges-id)
* [Exchanges-Id-Tickers](../../doc/controllers/exchanges.md#exchanges-id-tickers)
* [Exchanges-Id-Volume-Chart](../../doc/controllers/exchanges.md#exchanges-id-volume-chart)


# Exchanges

This endpoint allows you to **query all the supported exchanges with exchanges’ data (ID, name, country, ...) that have active trading volumes on CoinGecko**

```java
CompletableFuture<Exchanges> exchangesAsync(
    final Integer perPage,
    final Integer page)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `perPage` | `Integer` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `Integer` | Query, Optional | page through results, default: 1 |

## Response Type

[`Exchanges`](../../doc/models/exchanges.md)

## Example Usage

```java
exchangesController.exchangesAsync(null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Exchanges-List

This endpoint allows you to **query all the exchanges with ID and name**

```java
CompletableFuture<ExchangesList> exchangesListAsync(
    final StatusEnum status)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | [`StatusEnum`](../../doc/models/status-enum.md) | Query, Optional | filter by status of exchanges, default: active |

## Response Type

[`ExchangesList`](../../doc/models/exchanges-list.md)

## Example Usage

```java
exchangesController.exchangesListAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Exchanges-Id

This endpoint allows you to **query exchange’s data (name, year established, country, ...), exchange volume in BTC and top 100 tickers based on exchange’s ID**

```java
CompletableFuture<ExchangeData> exchangesIdAsync(
    final String id,
    final DexPairFormatEnum dexPairFormat)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `dexPairFormat` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`ExchangeData`](../../doc/models/exchange-data.md)

## Example Usage

```java
String id = "binance";

exchangesController.exchangesIdAsync(id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Exchanges-Id-Tickers

This endpoint allows you to **query exchange's tickers based on exchange’s ID**

```java
CompletableFuture<CoinsTickers> exchangesIdTickersAsync(
    final String id,
    final String coinIds,
    final Boolean includeExchangeLogo,
    final Integer page,
    final Boolean depth,
    final Order3Enum order,
    final DexPairFormatEnum dexPairFormat)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `coinIds` | `String` | Query, Optional | filter tickers by coin IDs, comma-separated if querying more than 1 coin <br> *refers to [`/coins/list`](/reference/coins-list). |
| `includeExchangeLogo` | `Boolean` | Query, Optional | include exchange logo, default: false |
| `page` | `Integer` | Query, Optional | page through results |
| `depth` | `Boolean` | Query, Optional | include 2% orderbook depth (Example: cost_to_move_up_usd & cost_to_move_down_usd),default: false |
| `order` | [`Order3Enum`](../../doc/models/order-3-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `dexPairFormat` | [`DexPairFormatEnum`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`CoinsTickers`](../../doc/models/coins-tickers.md)

## Example Usage

```java
String id = "binance";
String coinIds = "bitcoin";

exchangesController.exchangesIdTickersAsync(id, coinIds, null, null, null, null, null).thenAccept(result -> {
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
{
  "name": "Binance",
  "tickers": [
    {
      "base": "BTC",
      "target": "USDT",
      "market": {
        "name": "Binance",
        "identifier": "binance",
        "has_trading_incentive": false,
        "logo": "https://assets.coingecko.com/markets/images/52/small/binance.jpg?1706864274"
      },
      "last": 69476,
      "volume": 20242.03975,
      "cost_to_move_up_usd": 19320706.3958517,
      "cost_to_move_down_usd": 16360235.3694131,
      "converted_last": {
        "btc": 1.000205,
        "eth": 20.291404,
        "usd": 69498
      },
      "converted_volume": {
        "btc": 20249,
        "eth": 410802,
        "usd": 1406996874
      },
      "trust_score": "green",
      "bid_ask_spread_percentage": 0.010014,
      "timestamp": "2024-04-08T04:02:01+00:00",
      "last_traded_at": "2024-04-08T04:02:01+00:00",
      "last_fetch_at": "2024-04-08T04:03:00+00:00",
      "is_anomaly": false,
      "is_stale": false,
      "trade_url": "https://www.binance.com/en/trade/BTC_USDT?ref=37754157",
      "token_info_url": null,
      "coin_id": "bitcoin",
      "target_coin_id": "tether"
    }
  ]
}
```


# Exchanges-Id-Volume-Chart

This endpoint allows you to **query the historical volume chart data with time in UNIX and trading volume data in BTC based on exchange’s ID**

```java
CompletableFuture<List<List<Double>>> exchangesIdVolumeChartAsync(
    final String id,
    final DaysEnum days)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | exchange ID or derivatives exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list) or [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |

## Response Type

`List<List<Double>>`

## Example Usage

```java
String id = "binance";
DaysEnum days = DaysEnum.ENUM_1;

exchangesController.exchangesIdVolumeChartAsync(id, days).thenAccept(result -> {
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
    1711792200000,
    "306800.0517941023777005"
  ],
  [
    1711795800000,
    "302561.8185582217570913"
  ],
  [
    1711799400000,
    "298240.5127048246776691"
  ]
]
```


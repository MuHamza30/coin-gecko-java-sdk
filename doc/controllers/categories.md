# Categories

```java
CategoriesController categoriesController = client.getCategoriesController();
```

## Class Name

`CategoriesController`

## Methods

* [Coins-Categories-List](../../doc/controllers/categories.md#coins-categories-list)
* [Coins-Categories](../../doc/controllers/categories.md#coins-categories)


# Coins-Categories-List

This endpoint allows you to **query all the coins categories on CoinGecko**

```java
CompletableFuture<CategoriesList> coinsCategoriesListAsync()
```

## Response Type

[`CategoriesList`](../../doc/models/categories-list.md)

## Example Usage

```java
categoriesController.coinsCategoriesListAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Coins-Categories

This endpoint allows you to **query all the coins categories with market data (market cap, volume, ...) on CoinGecko**

```java
CompletableFuture<Categories> coinsCategoriesAsync(
    final Order2Enum order)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order2Enum`](../../doc/models/order-2-enum.md) | Query, Optional | sort results by field, default: market_cap_desc |

## Response Type

[`Categories`](../../doc/models/categories.md)

## Example Usage

```java
categoriesController.coinsCategoriesAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Trending

```java
TrendingController trendingController = client.getTrendingController();
```

## Class Name

`TrendingController`


# Trending-Search

This endpoint allows you **query trending search coins, NFTs and categories on CoinGecko in the last 24 hours**

```java
CompletableFuture<TrendingSearch> trendingSearchAsync()
```

## Response Type

[`TrendingSearch`](../../doc/models/trending-search.md)

## Example Usage

```java
trendingController.trendingSearchAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


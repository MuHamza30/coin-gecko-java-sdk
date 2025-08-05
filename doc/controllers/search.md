# Search

```java
SearchController searchController = client.getSearchController();
```

## Class Name

`SearchController`


# Search-Data

This endpoint allows you to **search for coins, categories and markets listed on CoinGecko**

```java
CompletableFuture<Search> searchDataAsync(
    final String query)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `String` | Query, Required | search query |

## Response Type

[`Search`](../../doc/models/search.md)

## Example Usage

```java
String query = "query0";

searchController.searchDataAsync(query).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


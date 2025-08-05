# Companies Beta

```java
CompaniesBetaController companiesBetaController = client.getCompaniesBetaController();
```

## Class Name

`CompaniesBetaController`


# Companies-Public-Treasury

This endpoint allows you **query public companies’ Bitcoin or Ethereum holdings**

```java
CompletableFuture<CompaniesTreasury> companiesPublicTreasuryAsync(
    final CoinIdEnum coinId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `coinId` | [`CoinIdEnum`](../../doc/models/coin-id-enum.md) | Template, Required | coin ID |

## Response Type

[`CompaniesTreasury`](../../doc/models/companies-treasury.md)

## Example Usage

```java
CoinIdEnum coinId = CoinIdEnum.BITCOIN;

companiesBetaController.companiesPublicTreasuryAsync(coinId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Ping

```java
PingController pingController = client.getPingController();
```

## Class Name

`PingController`


# Ping-Server

This endpoint allows you to **check the API server status**

```java
CompletableFuture<Ping> pingServerAsync()
```

## Response Type

[`Ping`](../../doc/models/ping.md)

## Example Usage

```java
pingController.pingServerAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


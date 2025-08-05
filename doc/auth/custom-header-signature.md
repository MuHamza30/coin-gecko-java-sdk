
# Custom Header Signature



Documentation for accessing and setting credentials for apiKeyAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| x-cg-demo-api-key | `String` | - | `xCgDemoApiKey` | `getXCgDemoApiKey()` |



**Note:** Auth credentials can be set using `apiKeyAuthCredentials` in the client builder and accessed through `getApiKeyAuthCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.coingecko.api.CoinGeckoPublicAPIV3Client;
import com.coingecko.api.authentication.ApiKeyAuthModel;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .apiKeyAuthCredentials(new ApiKeyAuthModel.Builder(
            "x-cg-demo-api-key"
        )
        .build())
    .build();
```



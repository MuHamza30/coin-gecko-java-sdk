
# Custom Query Parameter



Documentation for accessing and setting credentials for apiKeyQueryParam.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| x_cg_demo_api_key | `String` | - | `xCgDemoApiKey` | `getXCgDemoApiKey()` |



**Note:** Auth credentials can be set using `apiKeyQueryParamCredentials` in the client builder and accessed through `getApiKeyQueryParamCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.coingecko.api.CoinGeckoPublicAPIV3Client;
import com.coingecko.api.authentication.ApiKeyQueryParamModel;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .apiKeyQueryParamCredentials(new ApiKeyQueryParamModel.Builder(
            "x_cg_demo_api_key"
        )
        .build())
    .build();
```



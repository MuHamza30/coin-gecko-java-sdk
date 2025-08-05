
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| apiKeyAuthCredentials | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| apiKeyQueryParamCredentials | [`ApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```java
import com.coingecko.api.CoinGeckoPublicAPIV3Client;
import com.coingecko.api.authentication.ApiKeyAuthModel;
import com.coingecko.api.authentication.ApiKeyQueryParamModel;
import com.coingecko.api.exceptions.ApiException;
import java.io.IOException;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .httpClientConfig(configBuilder -> configBuilder
            .timeout(0))
    .apiKeyAuthCredentials(new ApiKeyAuthModel.Builder(
            "x-cg-demo-api-key"
        )
        .build())
    .apiKeyQueryParamCredentials(new ApiKeyQueryParamModel.Builder(
            "x_cg_demo_api_key"
        )
        .build())
    .build();
```

## CoinGecko Public API V3Client Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getPingController()` | Provides access to Ping controller. | `PingController` |
| `getSimpleController()` | Provides access to Simple controller. | `SimpleController` |
| `getCoinsController()` | Provides access to Coins controller. | `CoinsController` |
| `getContractController()` | Provides access to Contract controller. | `ContractController` |
| `getAssetPlatformsController()` | Provides access to AssetPlatforms controller. | `AssetPlatformsController` |
| `getCategoriesController()` | Provides access to Categories controller. | `CategoriesController` |
| `getExchangesController()` | Provides access to Exchanges controller. | `ExchangesController` |
| `getDerivativesController()` | Provides access to Derivatives controller. | `DerivativesController` |
| `getNFTsBetaController()` | Provides access to NFTsBeta controller. | `NFTsBetaController` |
| `getExchangeRatesController()` | Provides access to ExchangeRates controller. | `ExchangeRatesController` |
| `getSearchController()` | Provides access to Search controller. | `SearchController` |
| `getTrendingController()` | Provides access to Trending controller. | `TrendingController` |
| `getGlobalController()` | Provides access to Global controller. | `GlobalController` |
| `getCompaniesBetaController()` | Provides access to CompaniesBeta controller. | `CompaniesBetaController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getApiKeyAuthCredentials()` | The credentials to use with ApiKeyAuth. | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) |
| `getApiKeyQueryParamCredentials()` | The credentials to use with ApiKeyQueryParam. | [`ApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |


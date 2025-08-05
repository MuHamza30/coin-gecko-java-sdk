
# Getting Started with CoinGecko Public API V3

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>coin-gecko-sdk</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/coin-gecko-sdk/1.0.0

## Test the SDK

The generated code and the server can be tested using automatically generated test cases.
JUnit is used as the testing framework and test runner.

In Eclipse, for running the tests do the following:

1. Select the project CoinGeckoPublicAPIV3Lib from the package explorer.
2. Select `Run -> Run as -> JUnit Test` or use `Alt + Shift + X` followed by `T` to run the Tests.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| apiKeyAuthCredentials | [`ApiKeyAuthCredentials`](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| apiKeyQueryParamCredentials | [`ApiKeyQueryParamCredentials`](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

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

## Authorization

This API uses the following authentication schemes.

* [`apiKeyAuth (Custom Header Signature)`](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)
* [`apiKeyQueryParam (Custom Query Parameter)`](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Asset Platforms](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/asset-platforms.md)
* [NF Ts Beta](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/nf-ts-beta.md)
* [Exchange Rates](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/exchange-rates.md)
* [Companies Beta](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/companies-beta.md)
* [Ping](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/ping.md)
* [Simple](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/simple.md)
* [Coins](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/coins.md)
* [Contract](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/contract.md)
* [Categories](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/categories.md)
* [Exchanges](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/exchanges.md)
* [Derivatives](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/derivatives.md)
* [Search](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/search.md)
* [Trending](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/trending.md)
* [Global](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/controllers/global.md)

## SDK Infrastructure

### Configuration

* [Configuration Interface](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/MuHamza30/coin-gecko-java-sdk/tree/1.0.0/doc/date-time-helper.md)


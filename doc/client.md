
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `string(UrlEnum)` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum::ENUM_APITESTSHELLCOMNAEV` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| ocpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

```php
use EMobilityVMSPOCPIAPIsLib\Models\UrlEnum;
use EMobilityVMSPOCPIAPIsLib\Environment;
use EMobilityVMSPOCPIAPIsLib\Authentication\BearerAuthorizationCredentialsBuilder;
use EMobilityVMSPOCPIAPIsLib\Authentication\OcpiAuthorizationCredentialsBuilder;
use EMobilityVMSPOCPIAPIsLib\EMobilityVMSPOCPIAPIsClientBuilder;

$client = EMobilityVMSPOCPIAPIsClientBuilder::init()
    ->bearerAuthorizationCredentials(
        BearerAuthorizationCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->ocpiAuthorizationCredentials(
        OcpiAuthorizationCredentialsBuilder::init(
            'Authorization'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->url(UrlEnum::ENUM_APITESTSHELLCOMNAEV)
    ->build();
```

## eMobility VMSP OCPI APIs Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| getAccountController() | Gets AccountController |
| getCDRsPULLController() | Gets CDRsPULLController |
| getCDRsPUSHController() | Gets CDRsPUSHController |
| getCommandsController() | Gets CommandsController |
| getCommandsCallbackController() | Gets CommandsCallbackController |
| getLocationsPULLController() | Gets LocationsPULLController |
| getLocationsPUSHController() | Gets LocationsPUSHController |
| getSessionsPULLController() | Gets SessionsPULLController |
| getSessionsPUSHController() | Gets SessionsPUSHController |
| getTariffsPULLController() | Gets TariffsPULLController |
| getTariffsPUSHController() | Gets TariffsPUSHController |


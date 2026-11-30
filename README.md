
# Getting Started with eMobility VMSP OCPI APIs

## Introduction

eMobility VMSP OCPI APIs. This set of APIs are for North Americas Region. These set of APIs lets you manage

- Find & get list of all EV locations.
- Get updates on the status of the charger on updated locations.
- Manage CDRs (Charge Detail Records).
- Manage tariffs and pricing information.
- Manage accounts and their details.

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "shell/vmsp-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "shell/vmsp-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/shell/vmsp-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `string(UrlEnum)` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum::ENUM_APITESTSHELLCOMNAEV` |
| environment | [`Environment`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| bearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| ocpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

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

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuthorization (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)
* [`ocpiAuthorization (Custom Header Signature)`](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)

## List of APIs

* [CD Rs PULL](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/cd-rs-pull.md)
* [CD Rs PUSH](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/cd-rs-push.md)
* [Commands Callback](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/commands-callback.md)
* [Locations PULL](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/locations-pull.md)
* [Locations PUSH](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/locations-push.md)
* [Sessions PULL](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/sessions-pull.md)
* [Sessions PUSH](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/sessions-push.md)
* [Tariffs PULL](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/tariffs-pull.md)
* [Tariffs PUSH](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/tariffs-push.md)
* [Account](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/account.md)
* [Commands](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/controllers/commands.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/http-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/vmsp-sdk-php-sdk/tree/0.0.1/doc/api-exception.md)


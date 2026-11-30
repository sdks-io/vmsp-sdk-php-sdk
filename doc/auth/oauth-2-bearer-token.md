
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for bearerAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| AccessToken | `string` | The OAuth 2.0 Access Token to use for API requests. | `accessToken` | `getAccessToken()` |



**Note:** Auth credentials can be set using `BearerAuthorizationCredentialsBuilder::init()` in `bearerAuthorizationCredentials` method in the client builder and accessed through `getBearerAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use EMobilityVMSPOCPIAPIsLib\Authentication\BearerAuthorizationCredentialsBuilder;
use EMobilityVMSPOCPIAPIsLib\EMobilityVMSPOCPIAPIsClientBuilder;

$client = EMobilityVMSPOCPIAPIsClientBuilder::init()
    ->bearerAuthorizationCredentials(
        BearerAuthorizationCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->build();
```



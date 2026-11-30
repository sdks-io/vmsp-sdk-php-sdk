
# Custom Header Signature



Documentation for accessing and setting credentials for ocpiAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `string` | A fixed token header. Format `Token <token_value>`. | `authorization` | `getAuthorization()` |



**Note:** Auth credentials can be set using `OcpiAuthorizationCredentialsBuilder::init()` in `ocpiAuthorizationCredentials` method in the client builder and accessed through `getOcpiAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```php
use EMobilityVMSPOCPIAPIsLib\Authentication\OcpiAuthorizationCredentialsBuilder;
use EMobilityVMSPOCPIAPIsLib\EMobilityVMSPOCPIAPIsClientBuilder;

$client = EMobilityVMSPOCPIAPIsClientBuilder::init()
    ->ocpiAuthorizationCredentials(
        OcpiAuthorizationCredentialsBuilder::init(
            'Authorization'
        )
    )
    ->build();
```



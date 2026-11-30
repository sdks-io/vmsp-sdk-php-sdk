# Tariffs PUSH

```php
$tariffsPUSHController = $client->getTariffsPUSHController();
```

## Class Name

`TariffsPUSHController`


# Receiver Put Tariff

Push new or updated Tariff object to the eMSP.

```php
function receiverPutTariff(
    string $xRequestID,
    string $xCorrelationID,
    string $countryCode,
    string $partyId,
    string $tariffId,
    Tariff $body
): OCPIResponse
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `countryCode` | `string` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `string` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `tariffId` | `string` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Tariff`](../../doc/models/tariff.md) | Body, Required | New or updated Tariff object. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$countryCode = 'country_code0';

$partyId = 'party_id2';

$tariffId = 'tariff_id0';

$body = TariffBuilder::init(
    'country_code6',
    'party_id8',
    'id6',
    'currency6',
    TaxIncludedEnum::YES,
    [
        TariffElementBuilder::init(
            [
                PriceComponentBuilder::init(
                    TariffDimensionTypeEnum::CONGESTION_TIME,
                    107.9,
                    52
                )->build()
            ]
        )->build()
    ],
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->shellServiceProductId('ionna-premium')
    ->shellServiceProviderName('ChargingNetwork')
    ->shellServiceName('IONNA Premium')
    ->build();

$tariffsPUSHController = $client->getTariffsPUSHController();

try {
    $result = $tariffsPUSHController->receiverPutTariff(
        $xRequestID,
        $xCorrelationID,
        $countryCode,
        $partyId,
        $tariffId,
        $body
    );
    echo 'OCPIResponse:';
    var_dump($result);
} catch (OCPIErrorResponseException $exp) {
    echo 'Caught OCPIErrorResponseException:', $exp;
} catch (OCPIUnauthorizedResponseException $exp) {
    echo 'Caught OCPIUnauthorizedResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |


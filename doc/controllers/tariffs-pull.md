# Tariffs PULL

```php
$tariffsPULLController = $client->getTariffsPULLController();
```

## Class Name

`TariffsPULLController`

## Methods

* [Sender Get Tariffs](../../doc/controllers/tariffs-pull.md#sender-get-tariffs)
* [Sender Get Tariff](../../doc/controllers/tariffs-pull.md#sender-get-tariff)


# Sender Get Tariffs

Fetch information about all Tariffs. If additional parameters date_from and/or date_to
are provided, only Tariffs with last_updated between the given date_from (including)
and date_to (excluding) will be returned. This request is paginated.

```php
function senderGetTariffs(
    string $xRequestID,
    string $xCorrelationID,
    ?\DateTime $dateFrom = null,
    ?\DateTime $dateTo = null,
    ?int $offset = 0,
    ?int $limit = null
): V3TariffsResponse
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `dateFrom` | `?DateTime` | Query, Optional | Only return objects that have last_updated after or equal to this Date/Time (inclusive). |
| `dateTo` | `?DateTime` | Query, Optional | Only return objects that have last_updated up to this Date/Time, but not including (exclusive). |
| `offset` | `?int` | Query, Optional | The offset of the first object returned. Default is 0.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |
| `limit` | `?int` | Query, Optional | Maximum number of objects to GET.<br><br>**Constraints**: `>= 1` |

## Response Type

**200**: Successful response containing a list of Tariffs.

[`V3TariffsResponse`](../../doc/models/v3-tariffs-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$offset = 0;

$tariffsPULLController = $client->getTariffsPULLController();

try {
    $result = $tariffsPULLController->senderGetTariffs(
        $xRequestID,
        $xCorrelationID,
        null,
        null,
        $offset
    );
    echo 'V3TariffsResponse:';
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


# Sender Get Tariff

Fetch a specific Tariff by its ID.

```php
function senderGetTariff(
    string $xRequestID,
    string $xCorrelationID,
    string $tariffId,
    ?string $oCPIToCountryCode = 'US',
    ?string $oCPIToPartyId = null
): V3TariffsResponse1
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `tariffId` | `string` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `oCPIToCountryCode` | `?string` | Header, Optional | 'country code' of the CPO this message is to be sent to. This must match the `country_code` field of the entity. When it is not provided, the country code is "US".<br><br>**Default**: `'US'`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `?string` | Header, Optional | 'party id' of the CPO this message is to be sent to. This must match the `party_id` field of the entity.<br>When no party ID is provided and the entity_id starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |

## Response Type

**200**: Successful response containing a specific Tariff object.

[`V3TariffsResponse1`](../../doc/models/v3-tariffs-response-1.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$tariffId = 'tariff_id0';

$oCPIToCountryCode = 'US';

$oCPIToPartyId = 'GRL';

$tariffsPULLController = $client->getTariffsPULLController();

try {
    $result = $tariffsPULLController->senderGetTariff(
        $xRequestID,
        $xCorrelationID,
        $tariffId,
        $oCPIToCountryCode,
        $oCPIToPartyId
    );
    echo 'V3TariffsResponse1:';
    var_dump($result);
} catch (OCPIErrorResponseException $exp) {
    echo 'Caught OCPIErrorResponseException:', $exp;
} catch (OCPIUnauthorizedResponseException $exp) {
    echo 'Caught OCPIUnauthorizedResponseException:', $exp;
} catch (OCPIResponseErrorException $exp) {
    echo 'Caught OCPIResponseErrorException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught:', $exp;
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |
| 404 | The requested resource was not found. | [`OCPIResponseErrorException`](../../doc/models/ocpi-response-error-exception.md) |


# CD Rs PULL

```php
$cDRsPULLController = $client->getCDRsPULLController();
```

## Class Name

`CDRsPULLController`

## Methods

* [Sender Get Cdrs](../../doc/controllers/cd-rs-pull.md#sender-get-cdrs)
* [Sender Get Cdr](../../doc/controllers/cd-rs-pull.md#sender-get-cdr)


# Sender Get Cdrs

Fetch CDRs from the CPO's system. If additional parameters date_from and/or date_to
are provided, only CDRs with last_updated between the given date_from (including) and
date_to (excluding) will be returned. This request is paginated.

```php
function senderGetCdrs(
    string $xRequestID,
    string $xCorrelationID,
    ?\DateTime $dateFrom = null,
    ?\DateTime $dateTo = null,
    ?int $offset = 0,
    ?int $limit = null
): V3CdrsResponse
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

**200**: Successful response containing a list of CDRs.

[`V3CdrsResponse`](../../doc/models/v3-cdrs-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$offset = 0;

$cDRsPULLController = $client->getCDRsPULLController();

try {
    $result = $cDRsPULLController->senderGetCdrs(
        $xRequestID,
        $xCorrelationID,
        null,
        null,
        $offset
    );
    echo 'V3CdrsResponse:';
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


# Sender Get Cdr

Fetch a specific CDR by its ID.

```php
function senderGetCdr(string $xRequestID, string $xCorrelationID, string $cdrId): V3CdrsResponse1
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `string` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `string` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `cdrId` | `string` | Template, Required | CDR.id of the CDR object to retrieve.<br><br>**Constraints**: *Maximum Length*: `64` |

## Response Type

**200**: Successful response containing a specific CDR object.

[`V3CdrsResponse1`](../../doc/models/v3-cdrs-response-1.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$cdrId = 'cdr_id6';

$cDRsPULLController = $client->getCDRsPULLController();

try {
    $result = $cDRsPULLController->senderGetCdr(
        $xRequestID,
        $xCorrelationID,
        $cdrId
    );
    echo 'V3CdrsResponse1:';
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


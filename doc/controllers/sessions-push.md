# Sessions PUSH

```php
$sessionsPUSHController = $client->getSessionsPUSHController();
```

## Class Name

`SessionsPUSHController`


# Receiver Put Session

Inform the eMSP's system about a new/updated Session object in the CPO's system.

When a PUT request is received for an existing Session object (the object is PUT to the
same URL), the newly received Session object SHALL replace the existing object.

Any charging_periods from the existing object SHALL be replaced by the charging_periods
from the newly received Session object. If the new Session object does not contain
charging_periods (field is omitted or contains an empty list), the charging_periods of
the existing object SHALL be removed (replaced by the new empty list).

```php
function receiverPutSession(
    string $xRequestID,
    string $xCorrelationID,
    string $countryCode,
    string $partyId,
    string $sessionId,
    Session $body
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
| `sessionId` | `string` | Template, Required | Session.id of the Session object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `36` |
| `body` | [`Session`](../../doc/models/session.md) | Body, Required | New or updated Session object. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```php
$xRequestID = 'X-Request-ID2';

$xCorrelationID = 'X-Correlation-ID2';

$countryCode = 'country_code0';

$partyId = 'party_id2';

$sessionId = 'session_id8';

$body = SessionBuilder::init(
    'country_code6',
    'party_id8',
    'id6',
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z'),
    137.82,
    CdrTokenBuilder::init(
        'country_code8',
        'party_id4',
        TokenTypeEnum::OTHER,
        'contract_id0'
    )->build(),
    AuthMethodEnum::WHITELIST,
    'location_id0',
    'evse_uid0',
    'currency6',
    SessionStatusEnum::RESERVATION,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)->build();

$sessionsPUSHController = $client->getSessionsPUSHController();

try {
    $result = $sessionsPUSHController->receiverPutSession(
        $xRequestID,
        $xCorrelationID,
        $countryCode,
        $partyId,
        $sessionId,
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


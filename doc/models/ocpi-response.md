
# OCPI Response

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | `?array` | Optional | Response data object or list of objects. | getData(): ?array | setData(?array data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\OCPIResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\ApiHelper;

$oCPIResponse = OCPIResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message2')
    ->data(ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```


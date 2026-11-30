
# V3 Commands STARTSESSION Response

## Structure

`V3CommandsSTARTSESSIONResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | [`?CommandResponse1`](../../doc/models/command-response-1.md) | Optional | Response data object or list of objects. | getData(): ?CommandResponse1 | setData(?CommandResponse1 data): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\V3CommandsSTARTSESSIONResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CommandResponse1Builder;
use EMobilityVMSPOCPIAPIsLib\Models\CommandResponseTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;

$v3CommandsSTARTSESSIONResponse = V3CommandsSTARTSESSIONResponseBuilder::init(
    1000,
    DateTimeHelper::fromRfc3339DateTimeRequired('2016-03-13T12:52:32.123Z')
)
    ->statusMessage('status_message8')
    ->data(
        CommandResponse1Builder::init(
            CommandResponseTypeEnum::ACCEPTED,
            58
        )
            ->message(
                [
                    DisplayTextBuilder::init(
                        'language2',
                        'text0'
                    )->build(),
                    DisplayTextBuilder::init(
                        'language2',
                        'text0'
                    )->build(),
                    DisplayTextBuilder::init(
                        'language2',
                        'text0'
                    )->build()
                ]
            )->build()
    )->build();
```


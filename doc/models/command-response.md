
# Command Response

The CommandResponse object is sent in the HTTP response body.
It contains the direct response from the CPO, not the response from the Charge Point.

## Structure

`CommandResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `result` | [`string(CommandResponseTypeEnum)`](../../doc/models/command-response-type-enum.md) | Required | Response to the command request from the eMSP to the CPO. | getResult(): string | setResult(string result): void |
| `timeout` | `int` | Required | Timeout for this command in seconds. When the Result is not received within this timeout, the eMSP can assume that the message might never be sent. | getTimeout(): int | setTimeout(int timeout): void |
| `message` | [`?(DisplayText[])`](../../doc/models/display-text.md) | Optional | Human-readable description of the result (if one can be provided), multiple languages can be provided. | getMessage(): ?array | setMessage(?array message): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CommandResponseBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CommandResponseTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;

$commandResponse = CommandResponseBuilder::init(
    CommandResponseTypeEnum::NOT_SUPPORTED,
    44
)
    ->message(
        [
            DisplayTextBuilder::init(
                'language2',
                'text0'
            )->build()
        ]
    )->build();
```


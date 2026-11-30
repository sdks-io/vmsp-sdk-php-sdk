
# Command Result

Result of the command request as sent by the Charge Point to the CPO,
forwarded to the eMSP.

## Structure

`CommandResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `result` | [`string(CommandResultTypeEnum)`](../../doc/models/command-result-type-enum.md) | Required | Result of the command that was sent to the Charge Point. | getResult(): string | setResult(string result): void |
| `message` | [`?(DisplayText[])`](../../doc/models/display-text.md) | Optional | Human-readable description of the reason (if one can be provided), multiple languages can be provided. | getMessage(): ?array | setMessage(?array message): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CommandResultBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\CommandResultTypeEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;

$commandResult = CommandResultBuilder::init(
    CommandResultTypeEnum::REJECTED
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


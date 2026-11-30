
# Emaid

## Structure

`Emaid`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `emaid` | `string` | Required | The eMAID string | getEmaid(): string | setEmaid(string emaid): void |
| `vin` | `?string` | Optional | Vehicle Identification Number | getVin(): ?string | setVin(?string vin): void |
| `pcid` | `?string` | Optional | Payment Contract ID | getPcid(): ?string | setPcid(?string pcid): void |
| `pkiContractStartDate` | `?DateTime` | Optional | PKI contract start date | getPkiContractStartDate(): ?\DateTime | setPkiContractStartDate(?\DateTime pkiContractStartDate): void |
| `pkiContractEndDate` | `?DateTime` | Optional | PKI contract end date | getPkiContractEndDate(): ?\DateTime | setPkiContractEndDate(?\DateTime pkiContractEndDate): void |
| `typeOfEmaid` | [`string(TypeOfEmaidEnum)`](../../doc/models/type-of-emaid-enum.md) | Required | The type of eMAID. | getTypeOfEmaid(): string | setTypeOfEmaid(string typeOfEmaid): void |
| `status` | [`string(Status2Enum)`](../../doc/models/status-2-enum.md) | Required | - | getStatus(): string | setStatus(string status): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\EmaidBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TypeOfEmaidEnum;
use EMobilityVMSPOCPIAPIsLib\Models\Status2Enum;
use EMobilityVMSPOCPIAPIsLib\Utils\DateTimeHelper;

$emaid = EmaidBuilder::init(
    'EMAID-0012345678',
    TypeOfEmaidEnum::PLUG_AND_CHARGE,
    Status2Enum::DEACTIVATED
)
    ->vin('1HGCM82633A123456')
    ->pcid('PCID-A1B2C3D4E5')
    ->pkiContractStartDate(DateTimeHelper::fromRfc3339DateTime('2026-01-01T00:00:00Z'))
    ->pkiContractEndDate(DateTimeHelper::fromRfc3339DateTime('2026-12-31T00:00:00Z'))
    ->build();
```


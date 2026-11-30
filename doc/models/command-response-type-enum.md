
# Command Response Type Enum

Response to the command request from the eMSP to the CPO.

## Enumeration

`CommandResponseTypeEnum`

## Fields

| Name |
|  --- |
| `NOT_SUPPORTED` |
| `REJECTED` |
| `ACCEPTED` |
| `UNKNOWN_SESSION` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\CommandResponseTypeEnum;

$commandResponseType = CommandResponseTypeEnum::ACCEPTED;
```


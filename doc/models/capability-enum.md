
# Capability Enum

The capabilities of an EVSE.

## Enumeration

`CapabilityEnum`

## Fields

| Name |
|  --- |
| `CHARGING_PROFILE_CAPABLE` |
| `CHARGING_PREFERENCES_CAPABLE` |
| `CHIP_CARD_SUPPORT` |
| `CONTACTLESS_CARD_SUPPORT` |
| `CREDIT_CARD_PAYABLE` |
| `DEBIT_CARD_PAYABLE` |
| `PED_TERMINAL` |
| `REMOTE_START_STOP_CAPABLE` |
| `RESERVABLE` |
| `RFID_READER` |
| `START_SESSION_CONNECTOR_REQUIRED` |
| `TOKEN_GROUP_CAPABLE` |
| `UNLOCK_CAPABLE` |
| `ISO_15118_2_PLUG_AND_CHARGE` |
| `ISO_15118_20_PLUG_AND_CHARGE` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\CapabilityEnum;

$capability = CapabilityEnum::DEBIT_CARD_PAYABLE;
```



# Cdr Token

Token information used to start a charging session, containing all relevant information to identify the unique token.

## Structure

`CdrToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `countryCode` | `string` | Required | ISO-3166 alpha-2 country code of the eMSP that 'owns' this Token.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getCountryCode(): string | setCountryCode(string countryCode): void |
| `partyId` | `string` | Required | ID of the eMSP that 'owns' this Token (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | getPartyId(): string | setPartyId(string partyId): void |
| `type` | [`string(TokenTypeEnum)`](../../doc/models/token-type-enum.md) | Required | The type of token. | getType(): string | setType(string type): void |
| `contractId` | `string` | Required | Uniquely identifies the EV Driver contract token within the eMSP's platform (and suboperator platforms). Recommended to follow the specification for eMA ID from "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br><br>**Constraints**: *Maximum Length*: `36` | getContractId(): string | setContractId(string contractId): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\CdrTokenBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TokenTypeEnum;

$cdrToken = CdrTokenBuilder::init(
    'country_code2',
    'party_id0',
    TokenTypeEnum::EMAID,
    'contract_id6'
)->build();
```


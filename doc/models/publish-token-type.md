
# Publish Token Type

Defines the set of values that identify a token to which a Location might be published.
At least one of the following fields SHALL be set: uid, visual_number, or group_id.
When uid is set, type SHALL also be set.
When visual_number is set, issuer SHALL also be set.

## Structure

`PublishTokenType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `uid` | `?string` | Optional | Unique ID by which this Token can be identified.<br><br>**Constraints**: *Maximum Length*: `36` | getUid(): ?string | setUid(?string uid): void |
| `type` | [`?string(TokenTypeEnum)`](../../doc/models/token-type-enum.md) | Optional | The type of token. | getType(): ?string | setType(?string type): void |
| `visualNumber` | `?string` | Optional | Visual readable number/identification as printed on the Token (RFID card).<br><br>**Constraints**: *Maximum Length*: `64` | getVisualNumber(): ?string | setVisualNumber(?string visualNumber): void |
| `issuer` | `?string` | Optional | Issuing company, most of the times the name of the company printed on the token (RFID card), not necessarily the eMSP.<br><br>**Constraints**: *Maximum Length*: `64` | getIssuer(): ?string | setIssuer(?string issuer): void |
| `groupId` | `?string` | Optional | This ID groups a couple of tokens. This can be used to make two or more tokens work as one.<br><br>**Constraints**: *Maximum Length*: `36` | getGroupId(): ?string | setGroupId(?string groupId): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\PublishTokenTypeBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\TokenTypeEnum;

$publishTokenType = PublishTokenTypeBuilder::init()
    ->uid('uid8')
    ->type(TokenTypeEnum::EMAID)
    ->visualNumber('visual_number8')
    ->issuer('issuer8')
    ->groupId('group_id2')
    ->build();
```


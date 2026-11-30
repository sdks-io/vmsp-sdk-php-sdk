
# Display Text

Multi-language text with a language code and text value.

## Structure

`DisplayText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `language` | `string` | Required | Language Code ISO 639-1.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | getLanguage(): string | setLanguage(string language): void |
| `text` | `string` | Required | Text to be displayed to an end user. No markup, html etc. allowed.<br><br>**Constraints**: *Maximum Length*: `512` | getText(): string | setText(string text): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\DisplayTextBuilder;

$displayText = DisplayTextBuilder::init(
    'language2',
    'text0'
)->build();
```



# Business Details

Business details of an operator, suboperator, or owner.

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | Name of the operator.<br><br>**Constraints**: *Maximum Length*: `100` | getName(): string | setName(string name): void |
| `website` | `?string` | Optional | Link to the operator's website. | getWebsite(): ?string | setWebsite(?string website): void |
| `logo` | [`?Image`](../../doc/models/image.md) | Optional | This class references an image related to an EVSE in terms of a file name or url.<br>Per charge point an unlimited number of images of each type is allowed.<br>Recommended are at least two images where one is a network or provider logo and the second is a station photo. | getLogo(): ?Image | setLogo(?Image logo): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\BusinessDetailsBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ImageBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ImageCategoryEnum;

$businessDetails = BusinessDetailsBuilder::init(
    'name8'
)
    ->website('website4')
    ->logo(
        ImageBuilder::init(
            'url8',
            ImageCategoryEnum::OTHER,
            'type6'
        )
            ->thumbnail('thumbnail0')
            ->width(88)
            ->height(60)
            ->build()
    )
    ->build();
```


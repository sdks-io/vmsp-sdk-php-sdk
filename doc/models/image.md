
# Image

This class references an image related to an EVSE in terms of a file name or url.
Per charge point an unlimited number of images of each type is allowed.
Recommended are at least two images where one is a network or provider logo and the second is a station photo.

## Structure

`Image`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `url` | `string` | Required | URL from where the image data can be fetched through a web browser. | getUrl(): string | setUrl(string url): void |
| `thumbnail` | `?string` | Optional | URL from where a thumbnail of the image can be fetched through a web browser. | getThumbnail(): ?string | setThumbnail(?string thumbnail): void |
| `category` | [`string(ImageCategoryEnum)`](../../doc/models/image-category-enum.md) | Required | The category of an image to obtain the correct usage in a user presentation. The category has to be set accordingly to the image content in order to guarantee the right usage. | getCategory(): string | setCategory(string category): void |
| `type` | `string` | Required | Image type like: gif, jpeg, png, svg.<br><br>**Constraints**: *Maximum Length*: `4` | getType(): string | setType(string type): void |
| `width` | `?int` | Optional | Width of the full scale image. | getWidth(): ?int | setWidth(?int width): void |
| `height` | `?int` | Optional | Height of the full scale image. | getHeight(): ?int | setHeight(?int height): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\ImageBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\ImageCategoryEnum;

$image = ImageBuilder::init(
    'url0',
    ImageCategoryEnum::OPERATOR,
    'type6'
)
    ->thumbnail('thumbnail2')
    ->width(228)
    ->height(120)
    ->build();
```



# OCPI Command Response

## Structure

`OCPICommandResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `?int` | Optional | OCPI status code, any value other than 1000 indicates an error. | getStatusCode(): ?int | setStatusCode(?int statusCode): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\OCPICommandResponseBuilder;

$oCPICommandResponse = OCPICommandResponseBuilder::init()
    ->statusCode(2001)
    ->build();
```


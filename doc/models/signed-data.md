
# Signed Data

This class contains all the information of the signed data. Which encoding method is used,
if needed, the public key and a list of signed values.

## Structure

`SignedData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `encodingMethod` | `string` | Required | The name of the encoding used in the SignedData field. This is the name given to the encoding by a company or group of companies.<br><br>**Constraints**: *Maximum Length*: `36` | getEncodingMethod(): string | setEncodingMethod(string encodingMethod): void |
| `encodingMethodVersion` | `?int` | Optional | Version of the EncodingMethod (when applicable). | getEncodingMethodVersion(): ?int | setEncodingMethodVersion(?int encodingMethodVersion): void |
| `publicKey` | `?string` | Optional | Public key used to sign the data, base64 encoded.<br><br>**Constraints**: *Maximum Length*: `512` | getPublicKey(): ?string | setPublicKey(?string publicKey): void |
| `signedValues` | [`SignedValue[]`](../../doc/models/signed-value.md) | Required | One or more signed values.<br><br>**Constraints**: *Minimum Items*: `1` | getSignedValues(): array | setSignedValues(array signedValues): void |
| `url` | `?string` | Optional | URL that can be shown to an EV driver. This URL gives the EV driver the possibility to check the signed data from a charging session.<br><br>**Constraints**: *Maximum Length*: `512` | getUrl(): ?string | setUrl(?string url): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\SignedDataBuilder;
use EMobilityVMSPOCPIAPIsLib\Models\Builders\SignedValueBuilder;

$signedData = SignedDataBuilder::init(
    'encoding_method6',
    [
        SignedValueBuilder::init(
            'nature2',
            'plain_data4',
            'signed_data0'
        )->build()
    ]
)
    ->encodingMethodVersion(236)
    ->publicKey('public_key4')
    ->url('url6')
    ->build();
```


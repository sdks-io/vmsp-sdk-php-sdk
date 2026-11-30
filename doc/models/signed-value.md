
# Signed Value

This class contains the signed and the plain/unsigned data.
By decoding the data, the receiver can check if the content has not been altered.

## Structure

`SignedValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `nature` | `string` | Required | Nature of the value, in other words, the event this value belongs to.<br>Possible values: Start (value at the start of the Session), End (signed value at<br>the end of the Session), Intermediate (signed values taken during the Session).<br><br>**Constraints**: *Maximum Length*: `32` | getNature(): string | setNature(string nature): void |
| `plainData` | `string` | Required | The un-encoded string of data. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `512` | getPlainData(): string | setPlainData(string plainData): void |
| `signedData` | `string` | Required | Blob of signed data, base64 encoded. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `5000` | getSignedData(): string | setSignedData(string signedData): void |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\Builders\SignedValueBuilder;

$signedValue = SignedValueBuilder::init(
    'nature8',
    'plain_data0',
    'signed_data6'
)->build();
```


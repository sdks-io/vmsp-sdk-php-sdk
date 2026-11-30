
# Accounts OCPI Response Exception

OCPI Response envelope wrapping all successful responses.

## Structure

`AccountsOCPIResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | OCPI status code, 1000 for success. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `statusMessage` | `?string` | Optional | An optional status message which may help when debugging. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `DateTime` | Required | The time this message was generated. | getTimestamp(): \DateTime | setTimestamp(\DateTime timestamp): void |
| `data` | `?array` | Optional | Response data object or list of objects. | getData(): ?array | setData(?array data): void |

## Example

```php
try {
    // make the API call
} catch (AccountsOCPIResponseException $exp) {
    echo 'Caught AccountsOCPIResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught ApiException:', $exp;
}
```


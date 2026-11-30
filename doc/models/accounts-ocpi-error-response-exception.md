
# Accounts OCPI Error Response Exception

## Structure

`AccountsOCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | `?array` | Optional | - | getData(): ?array | setData(?array data): void |
| `statusCode` | `?int` | Optional | - | getStatusCode(): ?int | setStatusCode(?int statusCode): void |
| `statusMessage` | `?string` | Optional | - | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `?DateTime` | Optional | - | getTimestamp(): ?\DateTime | setTimestamp(?\DateTime timestamp): void |

## Example

```php
try {
    // make the API call
} catch (AccountsOCPIErrorResponseException $exp) {
    echo 'Caught AccountsOCPIErrorResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught ApiException:', $exp;
}
```


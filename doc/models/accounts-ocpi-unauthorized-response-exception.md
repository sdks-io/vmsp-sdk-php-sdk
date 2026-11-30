
# Accounts OCPI Unauthorized Response Exception

## Structure

`AccountsOCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `?int` | Optional | - | getStatusCode(): ?int | setStatusCode(?int statusCode): void |
| `statusMessage` | `?string` | Optional | - | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `?DateTime` | Optional | - | getTimestamp(): ?\DateTime | setTimestamp(?\DateTime timestamp): void |

## Example

```php
try {
    // make the API call
} catch (AccountsOCPIUnauthorizedResponseException $exp) {
    echo 'Caught AccountsOCPIUnauthorizedResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught ApiException:', $exp;
}
```


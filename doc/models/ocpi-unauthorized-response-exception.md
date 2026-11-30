
# OCPI Unauthorized Response Exception

## Structure

`OCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `?int` | Optional | OCPI status code. | getStatusCode(): ?int | setStatusCode(?int statusCode): void |
| `statusMessage` | `?string` | Optional | Human-readable error description. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `?DateTime` | Optional | - | getTimestamp(): ?\DateTime | setTimestamp(?\DateTime timestamp): void |

## Example

```php
try {
    // make the API call
} catch (OCPIUnauthorizedResponseException $exp) {
    echo 'Caught OCPIUnauthorizedResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught ApiException:', $exp;
}
```


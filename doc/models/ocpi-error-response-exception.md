
# OCPI Error Response Exception

## Structure

`OCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | `?array` | Optional | Optional additional error information.<br>Content is not strictly defined by OCPI and may be null. | getData(): ?array | setData(?array data): void |
| `statusCode` | `?int` | Optional | OCPI status code.<br>Any value other than 1000 indicates an error. | getStatusCode(): ?int | setStatusCode(?int statusCode): void |
| `statusMessage` | `?string` | Optional | Human-readable description of the error. | getStatusMessage(): ?string | setStatusMessage(?string statusMessage): void |
| `timestamp` | `?DateTime` | Optional | Timestamp when the error occurred. | getTimestamp(): ?\DateTime | setTimestamp(?\DateTime timestamp): void |

## Example

```php
try {
    // make the API call
} catch (OCPIErrorResponseException $exp) {
    echo 'Caught OCPIErrorResponseException:', $exp;
} catch (ApiException $exp) {
    echo 'Caught ApiException:', $exp;
}
```


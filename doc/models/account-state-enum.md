
# Account State Enum

Current state of the account:

* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step
* ACTIVE: user creation fully finished, e.g. also payment method added
* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired)

## Enumeration

`AccountStateEnum`

## Fields

| Name |
|  --- |
| `PENDING` |
| `ACTIVE` |
| `BLOCKED` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateEnum;

$accountState = AccountStateEnum::BLOCKED;
```


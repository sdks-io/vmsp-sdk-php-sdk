
# Account State Reason Enum

Reason for the current account state:

* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904
* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900
* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903
* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906
* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907
* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908
* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910

The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING)

## Enumeration

`AccountStateReasonEnum`

## Fields

| Name |
|  --- |
| `UNKNOWN` |
| `USER_PENDING_DELETION` |
| `USER_TERMS_NOT_ACCEPTED` |
| `PAYMENT_METHOD_NOT_SET_UP` |
| `PAYMENT_METHOD_CARD_EXPIRED` |
| `EMAID_NOT_CREATED` |
| `PAYMENT_FAILED` |

## Example

```php
use EMobilityVMSPOCPIAPIsLib\Models\AccountStateReasonEnum;

$accountStateReason = AccountStateReasonEnum::EMAID_NOT_CREATED;
```


**POST /api/movements/:movement_id/action_pages/:id/donation_payment_error(.:format)**

Sends a notification email to Platform Administrator reporting payment error.

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement Id |
| id<br>`Mandatory` | Action Page Id |
| payment_error_data[error_code]<br>`Optional` | Payment error code got from Payment Gateway |
| payment_error_data[message]<br>`Mandatory` | Payment error message got from Payment Gateway |
| payment_error_data[donation_payment_method]<br>`Mandatory` | Payment donation method used on failed transaction |
| payment_error_data[donation_amount_in_cents]<br>`Mandatory` | Payment donation amount in cents used on failed transaction  |
| payment_error_data[donation_currency]<br>`Mandatory` | Payment donation currency used on failed transaction |
| member_info[first_name]<br>`Optional` | Member first name used on failed transaction |
| member_info[last_name]<br>`Optional` | Member last name used on failed transaction |
| member_info[email]<br>`Optional` | Member email used on failed transaction |
| member_info[country_iso]<br>`Optional` |  Member country iso on failed transaction |
| member_info[language_iso] <br>`Optional` |  Member language iso used on failed transaction |
| member_info[reference] <br>`Optional` | Member reference used on failed transaction  |

## Response

### **Status Code**

`201` if Successful 

### **Content**

| Field | Description |
| ------------------ | ------------- |
| **success** | True if operation went OK, false otherwise  |

## **Example Request**

Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>

payment_error_data%5Berror_code%5D=1111&payment_error_data%5Bmessage%5D=An error occurred&payment_error_data%5Bdonation_payment_method%5D=credit_card&payment_error_data%5Bdonation_amount_in_cents%5D=10000&payment_error_data%5Bdonation_currency%5D=usd&member_info%5Bfirst_name%5D=John&member_info%5Blast_name%5D=Doe&member_info%5Bemail%5D=john.doe@example.com&member_info%5Bcountry_iso%5D=us&member_info%5Blanguage_iso%5D=en

## **Example Response**
201 (OK)<br>
Content-Type: application/json<br>
```json
{"success":true}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
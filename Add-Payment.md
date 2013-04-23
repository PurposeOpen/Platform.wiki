**POST /api/movements/:movement_id/donations/add_payment(.:format)**

Adds a new payment for a recurring donation

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      |  Movement Identifier Related to current Donation|
| transaction_id<br>`Mandatory`      | New Payment Gateway Transaction Identifier Associated to current payment |
| subscription_id<br>`Mandatory`      | Donation Subscription Identifier  |
| amount_in_cents<br>`Mandatory`      | Donation Amount |
| order_number<br>`Mandatory`      | Invoice Number |

## Response

### **Status Code**

`200` if Successful<br>
`404` if Donation Not Found

### **Content**

| Field | Description |
| ------------------ | ------------- |
| **success** | true if processing went OK false otherwise. |
| **text** | Error description if donation can not be found. |


## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
subscription_id=6a3559a376a641949c7dd32baa289645&amount_in_cents=1000&transaction_id=1aa1b2c3dd01234a7111122dddaa0fff&order_number=1e14528519c34386af3f2163693fdba5
```

## **Example Response**
200 (OK)<br>
Content-Type: application/json

```json
{"success": true}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
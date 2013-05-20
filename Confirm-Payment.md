**POST /api/movements/:movement_id/donations/confirm_payment(.:format)**

Marks a donation as confirmed (active)

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      | Movement Identifier Related to current Donation |
| transaction_id<br>`Mandatory`      | Payment Gateway Transaction Identifier Associated to current payment |

## Response

### **Status Code**

`200` if Successful<br>
`404` if Donation Not Found

### **Content**

| Field | Description |
| ------------------ | ------------- |
| **text** | error description if donation can not be found. |


## **Example Request**
POST /api/movements/test-movement/donations/confirm_payment.json<br>
Content-Type: application/x-www-form-urlencoded<br>
```
transaction_id=1aa1b2c3dd01234a7111122dddaa0fff
```

## **Example Response**
200 (OK)<br>

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
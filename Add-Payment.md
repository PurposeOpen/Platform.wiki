**POST /api/movements/:movement_id/donations/add_payment(.:format)**

Adds a new payment for a recurring donation

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      |  |
| transaction_id<br>`Mandatory`      |  |
| subscription_id<br>`Mandatory`      |  |
| amount_in_cents<br>`Mandatory`      |  |
| order_number<br>`Mandatory`      |  |

## Response

## **Status Code**

`200` if Successful<br>
`404` if Donation Not Found

## **Content**

| Field | Description |
| ------------------ | ------------- |
| success | true if error processing went OK false otherwise. |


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
{"success": true
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
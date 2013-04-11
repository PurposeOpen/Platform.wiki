**POST /api/movements/:movement_id/donations/confirm_payment(.:format)**

Marks a donation as confirmed (active)

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      |  |
| transaction_id<br>`Mandatory`      |  |

## **Status Code**

`200` if Successful<br>
`404` if Donation Not Found

## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
transaction_id=1aa1b2c3dd01234a7111122dddaa0fff
```

## **Example Response**
200 (OK)<br>
Content-Type: application/json

```json
{"success": true
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
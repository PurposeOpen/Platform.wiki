**POST /api/movements/:movement_id/donations/handle_failed_payment(.:format)**

Processes the failed payment, sending an error notification email to admins

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      |  |
| action_page<br>`Mandatory`      |  |
| subscription_id<br>`Mandatory`      |  |
| error_code<br>`Optional`      |  |
| message<br>`Optional`      |  |
| member_email<br>`Optional`      |  |
| reference<br>`Optional`      |  |
| donation_amount_in_cents<br>`Optional`      |  |

## **Status Code**

`200` if Successful<br>

## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
action_page=1234&error_code=10780&message=Invalid Credit Card number&member_email=john.doe%40example.com&reference=ef8211e1-9b50-4263-a143-e97c7237a9be&subscription_id=fdfcc2d6-43a0-4946-bd64-c18361ac5cf5&donation_amount_in_cents=10000
```

## **Example Response**
200 (OK)<br>
Content-Type: application/json

```json
{"success": true
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
**GET /api/movements/:movement_id/members/member_info(.:format)**

Returns the requested member's data 

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      | Movement ID |
| email<br>`Mandatory`      | Email address of the user who's data we are requesting |

## Response

### **Status Code**

`200` if Successful

### **Content**

| Field | Description |
|---------------|------------------------|
| **success** | Boolean value indicating if member was found or not |
| **_Member's fields_**<br>i.e.: first_name, last_name, email, etc. | See [Member](https://github.com/PurposeOpen/Platform/wiki/Response-fields#member) |

## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
email=john.doe%40example.com

## **Example Response**
200 (OK)
Content-Type: application/json

```json
{"country_iso": "us",
"created_at": "2013-01-01T00:00:00Z",
"created_by": "Admin",
"deleted_at": null,
"email": "john.doe@example.com",
"first_name": "John",
"home_number": "555-5555",
"id": 12345,
"is_admin": false,
"is_member": true,
"is_volunteer": false,
"join_email_sent": null,
"language_id": 1,
"last_name": "Doe",
"mobile_number": "555-4444",
"movement_id": 1,
"name_safe": true,
"permanently_unsubscribed": null,
"postcode": "10011",
"random": 0.677343,
"source": "movement",
"state": "NY",
"street_address": "5th Avenue",
"suburb": "New York",
"updated_at": "2013-01-01T00:00:00Z",
"updated_by": "Admin",
"success": true
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
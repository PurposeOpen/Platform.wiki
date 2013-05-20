**GET /api/movements/:movement_id/members(.:format)**

Returns the requested member's data 

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      | Required Movement Identifier |
| email<br>`Mandatory`      | Email address of the user who's data we are requesting |

## Response

### **Status Code**

`200` if Successful<br>
`400` if email request parameter is not included or is empty<br>
`404` if member is Not Found

### **Content**

| Field | Description |
|---------------|------------------------|
| **_Member's fields_**<br>i.e.: first_name, last_name, email, etc. | See [Member](https://github.com/PurposeOpen/Platform/wiki/Response-fields#member) |

## **Example Request**
GET /api/movements/test-movement/members<br>
Content-Type: application/x-www-form-urlencoded<br>
```
email=newmember%40example.com
```

## **Example Response**
200 (OK) <br>
Content-Type: application/json <br>

```json
{"country_iso": "us",
"email": "john.doe@example.com",
"first_name": "John",
"home_number": "555-5555",
"id": 12345,
"last_name": "Doe",
"mobile_number": "555-4444",
"postcode": "10011",
"street_address": "5th Avenue",
"suburb": "New York"
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
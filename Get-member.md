**GET /api/movements/:movement_id/members(.:format)**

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
| **id** | Member's internal ID |
| **first_name** | Member's first name |
| **last_name** | Member's last name |
| **email** | Member's email address |
| **country_iso** | Member's country ISO code |
| **postcode** | Member's ZIP/Postcode |
| **home_number** | Member's home phone number |
| **mobile_number** | Member's mobile phone number |
| **street_address** | Member's street address |
| **suburb** | Member's suburb |

## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
email=john.doe%40example.com

## **Example Response**
200 (OK)
Content-Type: application/json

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
"suburb": "New York",
"success": true
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
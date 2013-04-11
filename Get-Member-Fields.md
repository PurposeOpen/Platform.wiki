**GET /api/movements/:movement_id/action_pages/:id/member_fields(.:format)**

Retrieves the required or missing member's fields for the requested member (identified by her email)

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement Id for which we want to retrieve member fields |
| id<br>`Mandatory` | Requested Content Page Id |
| email<br>`Mandatory` | Requested user ember email |
| callback<br>`Mandatory` | Javascript Function to callback after request completion|

## **Status Code**

`200` if Successful <br>

## **Example Request**

Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
callback=jQuery17102797016181781271_1364302780656&email=john.doe%40example.com
```

## **Example Response**
200 (OK)<br>
Content-Type: application/json<br>
```json
jQuery17102797016181781271_1364302780656(
{"member_fields":
	{
		"first_name":"required",
		"last_name":"required",
		"country":"required",
		"postcode":"refresh",
		"mobile_number":"optional",
		"home_number":"optional",
		"suburb":"optional",
		"street_address":"optional",
		"email":"required"
	}
})
```

**Remark:**
Depends on fields configured as required, optional, refresh or hidden (not retrieved).

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
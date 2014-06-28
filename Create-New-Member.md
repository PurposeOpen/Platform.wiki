**POST /api/movements/:movement_id/members(.:format)**

Creates a new Member on Platform for given movement id.<br> 
**Note:** This is intended to be used from the Join page, where **only** the member's email is supplied, therefore any other member fields sent on the request will be ignored and won't be assigned to the new member.

| Parameters         |               |
| ------------------ | ------------- |
| movement_id  <br>`Mandatory`      | Movement Id for which we want to create a new Member               |
| member[email] <br>`Mandatory`      | New Member Email Adress              |
| member[language] <br> `Mandatory` | New Member Language ISO Code |
| member[opt_in_ip_address] <br> `Optional` | IP address of the new member |
| member[opt_in_url] <br> `Optional` | URL of the page from which the new member subscribed |
| t <br>`Optional`      | Email tracking hash              |

## Response

### **Status Code**

`201` if Successful <br>
`422` if Failed

### **Content**

| Field | Description |
|---------------|------------------------|
| **success** | Boolean value indicating if member creation succedeed or not |
| **next_page_identifier** | Slug of the page to redirect users after member's creation |
| **member_id** | Created member's internal ID |
| **errors** | Array of error messages (if `success=false`) |
| **_Member's fields_**<br>i.e.: first_name, last_name, email, etc. | See [Member](https://github.com/PurposeOpen/Platform/wiki/Response-fields#member) |

## **Example Request**

POST /api/movements/test-movement/members.json<br>
Content-Type: application/x-www-form-urlencoded<br>
```
member%5Bemail%5D=newmember%40example.com%26member%5Blanguage%5D=en
```

## **Example Response**

201 (Created)<br>
Content-Type: application/json<br>
```json
{"success":true,
"next_page_identifier":1001,
"member_id":123,
"country_iso":null,
 "email":"newmember@example.com",
 "first_name":null,
 "home_number":null,
 "id":123,
 "last_name":null,
 "mobile_number":null,
 "postcode":null,
 "street_address":null,
 "suburb":null,
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
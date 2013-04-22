**POST /api/movements/:movement_id/members(.:format)**

Creates a new Member on Platform for given movement id

| Parameters         |               |
| ------------------ | ------------- |
| movement_id  <br>`Mandatory`      | Movement Id for which we want to create a new Member               |
| member[email] <br>`Mandatory`      | New Member Email Adress              |
| member[first_name] <br>`Optional` | New Member First Name              |
| member[last_name] <br>`Optional` | New Member Last Name               |
| member[mobile_number] <br>`Optional` | New Member Mobile Number              |
| member[home_number] <br>`Optional` | New Member Home Number              |
| member[street_address] <br>`Optional` | New Member Address              |
| member[suburb] <br>`Optional` | New Member Suburb Address              |
| member[country_iso] <br>`Optional` | New Member Country ISO Code              |
| member[postcode] <br>`Optional` | New Member Postal Code Address              |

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

Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: en<br>
member%5Bemail%5D=newmember%40example.com<br>

## **Example Response**

201 (Created)<br>
Content-Type: application/json<br>
```json
{"success":true,
"next_page_identifier":1001,
"member_id":123,
"country_iso":null,
 "created_at":"2013-02-22T16:43:25Z",
 "created_by":null,
 "deleted_at":null,
 "email":"newmember@example.com",
 "first_name":null,
 "home_number":null,
 "id":123,
 "is_admin":false,
 "is_member":true,
 "is_volunteer":false,
 "join_email_sent":true,
 "language_id":1,
 "last_name":null,
 "mobile_number":null,
 "movement_id":1,
 "name_safe":true,
 "permanently_unsubscribed":null,
 "postcode":null,
 "postcode_id":null,
 "random":0.326443,
 "source":"movement",
 "state":null,
 "street_address":null,
 "suburb":null,
 "tags":"",
 "updated_at":"2013-02-22T16:43:25Z",
 "updated_by":null,
 "success":true,
 "next_page_identifier":"join",
 "member_id":123
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
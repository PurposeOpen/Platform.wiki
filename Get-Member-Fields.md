**GET /api/movements/:movement_id/action_pages/:id/member_fields(.:format)**

Retrieves the required or missing member's fields for the requested member (identified by her email)

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement Id for which we want to retrieve member fields |
| id<br>`Mandatory` | Requested Content Page Id |
| email<br>`Mandatory` | Requested user ember email |
| callback<br>`Mandatory` | Javascript Function to callback after request completion|

## Response

### **Status Code**

`200` if Successful <br>

### **Content**

| Field | Description |
|---------------|------------------------|
| **first_name** | Member's first name. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **last_name** | Member's last name. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **country** | Member's country. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **postcode** | Member's ZIP/Postcode _(Only if country requires it)_. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **email** | Member's email. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **mobile_number** | Member's mobile phone number. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **home_number** | Member's home phone number. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **suburb** | Member's city / suburb. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |
| **street_address** | Member's street address. See [Note](https://github.com/PurposeOpen/Platform/wiki/_preview#note-these-fields-can-have-any-of-the-following-values-or-not-be-present-at-all-if-hidden-on-action-page--required-optional-or-refresh) below for possible values |

#####**Note:** These fields can have any of the following values or not be present at all (if `hidden` on action page):  `required`, `optional` or `refresh`.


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
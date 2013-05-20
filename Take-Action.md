**POST /api/:locale/movements/:movement_id/action_pages/:id/take_action(.:format)**

Take action on the requested action page's ask module which can be a Petition, Donation, Email Targerts, Join or Unsubscribe.

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement Id for which we want to retrieve member fields |
| locale<br>`Mandatory` | Action Page locale. Used to set the member's language |
| id<br>`Mandatory` | Action Page Id |
| member_info[first_name]<br>`Optional` | Member First Name |
| member_info[last_name]<br>`Optional` | Member Last Name  |
| member_info[country]<br>`Optional` | Member Country  |
| member_info[postcode]<br>`Optional` | Member Postcode address |
| member_info[email]<br>`Mandatory` |  Member email address |
| member_info[mobile_number]<br>`Optional` | Member mobile number |
| member_info[home_number]<br>`Optional` | Member home number  |
| member_info[suburb]<br>`Optional` | Member suburb address |
| member_info[street_address]<br>`Optional` | Member address |
| action_info[comment]<br>`Petitions`<br>`Optional` | Petition comment |
| action_info[currency]<br>`Donations`<br>`Mandatory` | Donation Currency |
| action_info[amount]<br>`Donations`<br>`Mandatory` | Donation Amount |
| action_info[payment_method]<br>`Donations`<br>`Mandatory` | Donation Payment Method |
| action_info[order_id]<br>`Donations`<br>`Optional` | Donation order id |
| action_info[transaction_id]<br>`Donations`<br>`Optional` | Donation transaction id |
| action_info[subscription_id]<br>`Donations`<br>`Optional` | Donation subscription id |
| action_info[subscription_amount]<br>`Donations`<br>`Optional` | Donation Subscription amount |
| action_info[confirmed]<br>`Donations`<br>`Mandatory` | Donation confirmation |
| action_info[frequency]<br>`Donations`<br>`Mandatory` | Donation frequency |
| action_info[cc_me]<br>`Email Targets`<br>`Optional` | Emails Targets cc/me |
| action_info[subject]<br>`Email Targets`<br>`Optional` | Email Targets Subject |
| action_info[body]<br>`Email Targets`<br>`Optional` |  Email Targets Body|

## Response

### **Status Code**

`201` if successful<br>
`400` if member already took the action<br>
`500` if any other error occur

### **Content**

| Field | Description |
| ------------------ | ------------- |
| **next_page_identifier** | Slug of the page to redirect after take action on current work-flow |
| **member_id** | Member identifier |

## **Example Request**
POST /api/en/movements/test-movement/action_pages/1234/take_action.json<br>
Content-Type: application/x-www-form-urlencoded<br>

Petition example:

```
member_info[email]=newmember@example.com&member_info[first_name]=john&member_info[last_name]=doe&member_info[country_iso]=us&member_info[postcode]=10011&member_info[mobile_number]=5555555&member_info[home_number]=5554444&member_info[suburb]=ny&member_info[street_address]=5th avenue 1234&action_info[comment]=this is a great comment
```

Donation example:
```
member_info[email]=newmember@example.com&member_info[first_name]=John&member_info[last_name]=Doe&member_info[country_iso]=us&member_info[postcode]=10011&member_info[mobile_number]=5555555&member_info[home_number]=5554444&member_info[suburb]=NY&member_info[street_address]=5th Avenue 1234&action_info[currency]=usd&action_info[amount]=1000&action_info[payment_method]=credit_card&action_info[order_id]=1234-12345-1234-12345&action_info[transaction_id]=6789-67890-6789-67890&action_info[confirmed]=true&action_info[frequency]=one_off
```

## **Example Response**
201 (OK)<br>
Content-Type: application/json<br>
```json
{"next_page_identifier":1234,
"member_id":1000
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
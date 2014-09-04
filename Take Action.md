**POST /api/:locale/movements/:movement_id/action_pages/:id/take_action(.:format)**

Take action on the requested action page's ask module which can be a Petition, Donation, Email Targets, Join or Unsubscribe.

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement Id for which we want to retrieve member fields |
| locale<br>`Mandatory` | Action Page locale. Used to set the member's language |
| id<br>`Mandatory` | Action Page Id |
| member_info[first_name]<br>`Optional` | Member First Name |
| member_info[last_name]<br>`Optional` | Member Last Name  |
| member_info[country_iso]<br>`Optional` | Member Country  |
| member_info[postcode]<br>`Optional` | Member Postcode address |
| member_info[email]<br>`Mandatory` |  Member email address |
| member_info[mobile_number]<br>`Optional` | Member mobile number |
| member_info[home_number]<br>`Optional` | Member home number  |
| member_info[suburb]<br>`Optional` | Member suburb address |
| member_info[street_address]<br>`Optional` | Member address |
| member_info[opt_in_ip_address]<br>`Optional` | IP address of the member |
| member_info[opt_in_url]<br>`Optional` | URL of the page from which the member took action |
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
| t<br>`All Actions`<br>`Optional` |  Email tracking hash|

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
member_info%5Bemail%5D=newmember%40example.com&member_info%5Bfirst_name%5D=john&member_info%5Blast_name%5D=doe&member_info%5Bcountry_iso%5D=us&member_info%5Bpostcode%5D=10011&member_info%5Bmobile_number%5D=5555555&member_info%5Bhome_number%5D=5554444&member_info%5Bsuburb%5D=ny&member_info%5Bstreet_address%5D=5th%20avenue%201234&action_info%5Bcomment%5D=this%20is%20a%20great%20comment
```

Donation example:
```
member_info%5Bemail%5D=newmember%40example.com&member_info%5Bfirst_name%5D=John&member_info%5Blast_name%5D=Doe&member_info%5Bcountry_iso%5D=us&member_info%5Bpostcode%5D=10011&member_info%5Bmobile_number%5D=5555555&member_info%5Bhome_number%5D=5554444&member_info%5Bsuburb%5D=NY&member_info%5Bstreet_address%5D=5th%20Avenue%201234&action_info%5Bcurrency%5D=usd&action_info%5Bamount%5D=1000&action_info%5Bpayment_method%5D=credit_card&action_info%5Border_id%5D=1234-12345-1234-12345&action_info%5Btransaction_id%5D=6789-67890-6789-67890&action_info%5Bconfirmed%5D=true&action_info%5Bfrequency%5D=one_off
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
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

## **Example Request**

***

Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: en<br>
member%5Bemail%5D=newmember%40example.com<br>

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
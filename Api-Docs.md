# REST API Resources
## Movements

## Members

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [POST /api/movements/:movement_id/members(.:format)](https://github.com/PurposeOpen/Platform/wiki/Create-New-Member)      | Creates a new member for the movement         |

## Action Pages

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [GET /api/movements/:movement_id/action_pages/:id/member_fields(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Member-Fields)      | Retrieves the required or missing member's fields for the requested member (identified by her email)
  |
| [POST /api/movements/:movement_id/action_pages/:id/take_action(.:format)](https://github.com/PurposeOpen/Platform/wiki/Take-Action)      | Take action on the requested action page's ask module which can be a Petition, Donation, Email Targerts, Join or Unsubscribe.
  |
| [POST /api/movements/:movement_id/action_pages/:id/donation_payment_error(.:format)](https://github.com/PurposeOpen/Platform/wiki/Donation-Payment-Error) | Sends a notification email to Platform admins reporting payment error.
  |
| [GET /api/movements/:movement_id/action_pages/:id/preview(.:format)](https://github.com/PurposeOpen/Platform/wiki/Action-Page-Preview) | Gets the preview of the Action Page with the requested ID
  |
| [GET /api/movements/:movement_id/action_pages/:id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Action-Page) | Gets the Action Page with the requested ID |

## Content Pages

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [GET /api/movements/:movement_id/action_pages/:id/member_fields(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Member-Fields)      | Retrieves the required or missing member's fields for the requested member (identified by her email)
  |
| [POST /api/movements/:movement_id/action_pages/:id/take_action(.:format)](https://github.com/PurposeOpen/Platform/wiki/Take-Action)      | Take action on the requested action page's ask module which can be a Petition, Donation, Email Targerts, Join or Unsubscribe.
  |
| [POST /api/movements/:movement_id/action_pages/:id/donation_payment_error(.:format)](https://github.com/PurposeOpen/Platform/wiki/Donation-Payment-Error) | Sends a notification email to Platform admins reporting payment error.
 |
| [GET /api/movements/:movement_id/action_pages/:id/preview(.:format)](https://github.com/PurposeOpen/Platform/wiki/Action-Page-Preview) | Gets the preview of the Action Page with the requested ID
 |
| [GET /api/movements/:movement_id/action_pages/:id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Action-Page-Preview) | Gets the Action Page with the requested ID |

## Activity Feed

| Resource                                                | Description                                   |
| ------------------------------------------------------- | --------------------------------------------- |
| [GET /api/movements/:movement_id/activity(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Activity-Feed)      | Retrieves the activity feed for the requested Content Module ID <br> if provided, otherwise it retrieves the activity feed for the whole movement  |
# REST API Resources
## Movements
| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [GET /api/:locale/movements/:movement_id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Movement)      | Returns movement and homepage info

## Members

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [POST /api/movements/:movement_id/members(.:format)](https://github.com/PurposeOpen/Platform/wiki/Create-New-Member)      | Creates a new member for the movement
  |
| [GET /api/movements/:movement_id/members(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-member)      | Returns the requested member's data   |

## Action Pages

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [GET /api/:locale/movements/:movement_id/action_pages/:id/member_fields(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Member-Fields)      | Retrieves the required or missing member's fields for the requested member (identified by her email)
  |
| [POST /api/:locale/movements/:movement_id/action_pages/:id/take_action(.:format)](https://github.com/PurposeOpen/Platform/wiki/Take-Action)      | Take action on the requested action page's ask module which can be a Petition, Donation, Email Targets, Join or Unsubscribe.
  |
| [GET /api/:locale/movements/:movement_id/action_pages/:id/preview(.:format)](https://github.com/PurposeOpen/Platform/wiki/Action-Page-Preview) | Gets the preview of the Action Page with the requested ID
  |
| [GET /api/:locale/movements/:movement_id/action_pages/:id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Action-Page) | Gets the Action Page with the requested ID |
  | 
| [GET /api/:locale/movements/:movement_id/action_pages/:id/share_counts(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Share-Counts)      | Retrieves the shares count for the requested action page
  |

## Donations

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [POST /api/movements/:movement_id/action_pages/:id/donation_payment_error(.:format)](https://github.com/PurposeOpen/Platform/wiki/Donation-Payment-Error) | Sends a notification email to Platform admins reporting payment error.
  |
| [GET /api/movements/:movement_id/donations/:id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Donation)      | Returns a Donation with the requested subscription ID 
  |
| [POST /api/movements/:movement_id/donations/confirm_payment(.:format)](https://github.com/PurposeOpen/Platform/wiki/Confirm-Payment)      | Marks a donation as confirmed (active)     
  |
| [POST /api/movements/:movement_id/donations/add_payment(.:format)](https://github.com/PurposeOpen/Platform/wiki/Add-Payment)      | Adds a new payment for a recurring donation 
  |
| [POST /api/movements/:movement_id/donations/handle_failed_payment(.:format)](https://github.com/PurposeOpen/Platform/wiki/Handle-Failed-Payment)      | Processes the failed payment, sending an error notification email to admins   |

## Content Pages

| Resource                                                | Description                                   | 
| ------------------------------------------------------- | --------------------------------------------- | 
| [GET /api/:locale/movements/:movement_id/content_pages/:id/preview(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Content-Page-Preview)      | Gets the preview of the Content Page with the requested ID
  |
| [GET /api/:locale/movements/:movement_id/content_pages/:id(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Content-Page)      | Gets the Content Page with the requested ID  |

## Activity Feed

| Resource                                                | Description                                   |
| ------------------------------------------------------- | --------------------------------------------- |
| [GET /api/:locale/movements/:movement_id/activity(.:format)](https://github.com/PurposeOpen/Platform/wiki/Get-Activity-Feed)      | Retrieves the activity feed for the requested Content Module ID <br> if provided, otherwise it retrieves the activity feed for the whole movement  |

## Shares

| Resource                                                | Description                                   |
| ------------------------------------------------------- | --------------------------------------------- |
| [POST /api/movements/:movement_id/shares(.:format)](https://github.com/PurposeOpen/Platform/wiki/Create-Share)      | Creates a new share for the requested action page, user and type of share  |

## External Activity Events (Coming Soon)

| Resource                                                | Description                                   |
| ------------------------------------------------------- | --------------------------------------------- |
| [POST /api/movements/:movement_id/external_activity_events(.:format)](https://github.com/PurposeOpen/Platform/wiki/Create-External-Activity-Event)      | Create an external activity event. This is useful for integrating 3rd party action and member data (for example from [ControlShift](http://http://www.controlshiftlabs.com/)) with the Platform's member data and list cutting/blasting features.  |
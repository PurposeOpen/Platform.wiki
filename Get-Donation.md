**GET /api/movements/:movement_id/donations/:id(.:format)**

Returns a Donation with the requested subscription ID

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      | Movement Identifier Related to current Donation |
| subscription_id<br>`Mandatory`      | Subscription ID |

## Response

## **Status Code**

`200` if Successful<br>
`404` if Not Found

## **Content**

| Field | Description |
| ------------------ | ------------- |
| active ||
| amount_in_cents ||
| amount_in_dollar_cents ||
| content_module_id ||
| created_at ||
| currency ||
| dismissed_at ||
| email_id ||
| flagged_because ||
| flagged_since ||
| frequency ||
| id ||
| identifier ||
| last_donated_at ||
| last_tried_at ||
| order_id ||
| page_id ||
| payment_method ||
| receipt_frequency ||
| recurring_trigger_id ||
| subscription_amount ||
| subscription_id ||
| transaction_id ||
| updated_at ||
| user_id ||
| user |  See [Member](https://github.com/PurposeOpen/Platform/wiki/Response-fields#member)  |
| action_page |  See [Action Page](https://github.com/PurposeOpen/Platform/wiki/Response-fields#action-page) |

## **Example Request**
Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
subscription_id=1aa1b2c3dd01234a7111122dddaa0fff
```

## **Example Response**
200 (OK)<br>
Content-Type: application/json

```json
{"active": false,
    "amount_in_cents": 0,
    "amount_in_dollar_cents": 0,
    "content_module_id": 327943,
    "created_at": "2013-03-11T19:30:26Z",
    "currency": "usd",
    "dismissed_at": null,
    "email_id": null,
    "flagged_because": null,
    "flagged_since": null,
    "frequency": "monthly",
    "id": 1783,
    "identifier": null,
    "last_donated_at": null,
    "last_tried_at": null,
    "order_id": null,
    "page_id": 35623,
    "payment_method": "credit_card",
    "receipt_frequency": null,
    "recurring_trigger_id": null,
    "subscription_amount": 100,
    "subscription_id": "1ec9b9e8ad02143a7138384dddba0fe1",
    "transaction_id": "1ec9b9e8ad02143a7138384dddba0fe1",
    "updated_at": "2013-03-11T19:30:26Z",
    "user_id": 2353851,
    "user": {
        "country_iso": "us",
        "created_at": "2013-01-07T14:48:09Z",
        "created_by": "Admin Admin",
        "deleted_at": null,
        "email": "bob@example.com",
        "first_name": "Bob",
        "home_number": null,
        "id": 2353851,
        "is_admin": false,
        "is_member": true,
        "is_volunteer": false,
        "join_email_sent": null,
        "language_id": 1,
        "last_name": "Harris",
        "mobile_number": null,
        "movement_id": 1,
        "name_safe": true,
        "permanently_unsubscribed": null,
        "postcode": "78708",
        "random": 0.894114,
        "source": "movement",
        "state": null,
        "street_address": null,
        "suburb": null,
        "updated_at": "2013-03-11T19:30:26Z",
        "updated_by": "Admin Admin"
    },
    "action_page": {
        "action_sequence_id": 15183,
        "alternate_key": null,
        "content_page_collection_id": null,
        "created_at": "2013-02-12T05:51:51Z",
        "created_by": "Admin Admin",
        "crowdring_campaign_name": null,
        "deleted_at": null,
        "id": 35623,
        "live_page_id": null,
        "movement_id": 1,
        "name": "C4 donation page",
        "no_wrapper": null,
        "paginate_main_content": false,
        "position": 1,
        "required_user_details": {
            "first_name": "required",
            "last_name": "required",
            "country": "required",
            "postcode": "required",
            "mobile_number": "hidden",
            "home_number": "hidden",
            "suburb": "hidden",
            "street_address": "hidden",
            "email": "required"
        },
        "slug": "c4-donation-page",
        "updated_at": "2013-03-27T19:42:46Z",
        "updated_by": "Admin Admin",
        "views": 0
    }
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)

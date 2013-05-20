**GET /api/:locale/movements/:movement_id/action_pages/:id/share_counts(.:format)**


Retrieves the shares count for the requested action page

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory` | Movement ID for which we want to retrieve the share counts |
| locale<br>`Mandatory` | Action Page localized version |
| id<br>`Mandatory` | Action Page Id for which we want to retrieve the share counts |

## Response

### **Status Code**

`200` if Successful<br>
`400` If Action Page ID not provided

### **Content**

| Field              | Description   |
| ------------------ | ------------- |
| **_Share counts_** | See [Share Counts](https://github.com/PurposeOpen/Platform/wiki/Response-fields#share-counts) |

## **Example Request**
GET /api/en/movements/test-movement/action_pages/909/share_counts.json

## **Example Response**
200 (OK)<br>
Content-Type: application/json<br>

```json
{"facebook":0,
"twitter":0,
"email":0
}
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
**GET /api/movements/:movement_id/shares/:id/share_counts(.:format)**

Retrieves the shares count for the requested action page

| Parameters         |               |
| ------------------ | ------------- |
| movement_id<br>`Mandatory`      | Movement ID for which we want to retrieve the share counts|
| page_id<br>`Mandatory`      | Action Page ID for which we want to retrieve the share counts              |
| id<br>`Optional`      | Action Page ID for which we want to retrieve the share counts              |

## Response

### **Status Code**

`200` if Successful<br>
`400` If Action Page ID not provided

### **Content**

| Field              | Description   |
| ------------------ | ------------- |
| **facebook**           | Facebook shares count             |
| **twitter**            | Twitter shares count              |
| **email**              | Email to a Friend shares count    |

## **Example Request**

Content-Type: application/x-www-form-urlencoded<br>
Accept-Language: "en"<br>
```
page_id=1234
```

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
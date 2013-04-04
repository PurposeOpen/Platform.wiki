**GET /api/movements/:movement_id/content_pages/:id/preview(.:format)**

Gets the preview of the Content Page with the requested ID 

| Parameters         |               |
| ------------------ | ------------- |
| movement_id  <br>`Mandatory`      | Movement Id for which we want to request the Content Page Preview               |
| id  <br>`Mandatory`      | Requested Content Page Id              |


## **Status Code**

`201` if Successful <br>
`404` Not Found

## **Example Request**

Accept-Language: "en"

## **Example Response**
200 (OK)<br>
Content-Type: application/json<br>
```javascript
{"featured_contents":{},
"id":35729,
"name":"API testing",
"type":"ContentPage",
"header_content_modules":[{"alternate_key":null,
"content":"This is the HEADER content",
"created_at":"2013-03-25T19:08:50Z",
"id":328733,
"language_id":1,
"live_content_module_id":328682,
"options":{},
"public_activity_stream_template":null,
"title":null,
"updated_at":"2013-03-25T19:08:50Z",
"type":"HtmlModule"}],
"main_content_modules":[{"alternate_key":null,
"content":"This is the MAIN content",
"created_at":"2013-03-25T19:08:51Z",
"id":328734,
"language_id":1,
"live_content_module_id":328686,
"options":{},
"public_activity_stream_template":null,
"title":null,
"updated_at":"2013-03-25T19:08:51Z",
"type":"HtmlModule"}],
"sidebar_content_modules":[{"alternate_key":null,
"content":"This is the SIDEBAR content",
"created_at":"2013-03-25T19:08:51Z",
"id":328735,
"language_id":1,
"live_content_module_id":328690,
"options":{},
"public_activity_stream_template":null,
"title":null,
"updated_at":"2013-03-25T19:08:51Z",
"type":"HtmlModule"}]
}"
```

[back](https://github.com/PurposeOpen/Platform/wiki/API-Docs)
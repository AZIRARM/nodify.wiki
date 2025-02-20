# Integrating Content Clicks with Nodify Headless CMS

## Overview
This documentation describes how to integrate and manage content clicks using the **Nodify Headless CMS** API. The API allows you to track and retrieve user interactions with content items.

## Base URL
```
https://api.nodifycms.com/v0/content-clicks
```

## Endpoints

### Retrieve a Content Click by Content Code
**GET** `/contentCode/{code}`

#### Description
Fetch a specific content click entry using its content code.

#### Request
```
GET /v0/content-clicks/contentCode/{code}
```

#### Response
- **200 OK**: Returns the content click data.
- **404 Not Found**: Content click not found.

---

### Record a Content Click
**PATCH** `/contentCode/{code}`

#### Description
Registers a content click for a given content code.

#### Request
```
PATCH /v0/content-clicks/contentCode/{code}
```

#### Response
- **200 OK**: Content click recorded successfully.
- **400 Bad Request**: Invalid content code.

---

### Retrieve All Content Clicks
**GET** `/`

#### Description
Fetch all recorded content clicks.

#### Request
```
GET /v0/content-clicks
```

#### Response
- **200 OK**: Returns a list of all content clicks.

---

### Retrieve a Content Click by ID
**GET** `/id/{id}`

#### Description
Fetch a specific content click entry using its unique ID.

#### Request
```
GET /v0/content-clicks/id/{id}
```

#### Response
- **200 OK**: Returns the content click data.
- **404 Not Found**: Content click not found.

---

### Delete a Content Click by ID
**DELETE** `/id/{id}`

#### Description
Deletes a recorded content click by ID.

#### Request
```
DELETE /v0/content-clicks/id/{id}
```

#### Response
- **204 No Content**: Content click successfully deleted.
- **404 Not Found**: Content click not found.

---

### Retrieve Content Click Statistics
**GET** `/charts`

#### Description
Fetch statistics related to content clicks.

#### Request
```
GET /v0/content-clicks/charts
```

#### Response
- **200 OK**: Returns analytics data for content clicks.

---

## Authentication
Ensure that all requests are authenticated using an API key or OAuth token, depending on your API access level.

## Error Handling
Common HTTP response codes include:
- **400 Bad Request**: Invalid input data.
- **401 Unauthorized**: Authentication failure.
- **404 Not Found**: Resource not found.
- **500 Internal Server Error**: Unexpected server issue.

## Conclusion
Using this API, you can effectively track, retrieve, and manage content clicks within **Nodify Headless CMS**, gaining valuable insights into user interactions.


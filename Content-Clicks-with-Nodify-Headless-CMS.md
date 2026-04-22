# Integrating Content Clicks with Nodify Headless CMS

## Overview

This documentation describes how to integrate and manage content clicks using the **Nodify Headless CMS** API. Nodify is an **open source**, **Java**-based solution that allows you to track and retrieve user interactions with content items. With built-in **i18n** support, you can track clicks across multilingual content seamlessly.

Whether you are building a website, mobile app, or any digital experience, understanding content clicks helps you optimize user engagement and measure what resonates with your audience.

## Base URL

```
https://api.nodifycms.com/v0/content-clicks
```

All endpoints require authentication. Refer to the [Authentication](#authentication) section below.

## API Endpoints

### Retrieve a Content Click by Content Code

**GET** `/contentCode/{code}`

#### Description
Fetch a specific content click entry using its content code. Useful when you want to see how many times a particular piece of content (blog post, image, video, etc.) has been clicked.

#### Request Example

```http
GET /v0/content-clicks/contentCode/homepage-banner
```

#### Response (200 OK)

```json
{
  "id": "123",
  "contentCode": "homepage-banner",
  "clickCount": 1547,
  "lastClickedAt": "2026-04-22T10:30:00Z",
  "language": "en"
}
```

- **404 Not Found**: Content click not found.

---

### Record a Content Click

**PATCH** `/contentCode/{code}`

#### Description
Registers a content click for a given content code. Each call increments the click counter for that content item.

#### Request Example

```http
PATCH /v0/content-clicks/contentCode/promotional-article
```

#### Response (200 OK)

```json
{
  "message": "Content click recorded successfully",
  "contentCode": "promotional-article",
  "newClickCount": 42
}
```

- **400 Bad Request**: Invalid content code.

---

### Retrieve All Content Clicks

**GET** `/`

#### Description
Fetch all recorded content clicks. Useful for exporting data or building custom dashboards.

#### Request Example

```http
GET /v0/content-clicks
```

#### Response (200 OK)

```json
[
  {
    "id": "123",
    "contentCode": "homepage-banner",
    "clickCount": 1547
  },
  {
    "id": "456",
    "contentCode": "footer-link",
    "clickCount": 892
  }
]
```

---

### Retrieve a Content Click by ID

**GET** `/id/{id}`

#### Description
Fetch a specific content click entry using its unique ID.

#### Request Example

```http
GET /v0/content-clicks/id/123
```

#### Response (200 OK)

```json
{
  "id": "123",
  "contentCode": "homepage-banner",
  "clickCount": 1547,
  "lastClickedAt": "2026-04-22T10:30:00Z"
}
```

- **404 Not Found**: Content click not found.

---

### Delete a Content Click by ID

**DELETE** `/id/{id}`

#### Description
Deletes a recorded content click by ID. Useful for data cleanup or resetting counters.

#### Request Example

```http
DELETE /v0/content-clicks/id/123
```

#### Response
- **204 No Content**: Content click successfully deleted.
- **404 Not Found**: Content click not found.

---

### Retrieve Content Click Statistics

**GET** `/charts`

#### Description
Fetch aggregated statistics and analytics data for content clicks. Perfect for visualization and reporting.

#### Request Example

```http
GET /v0/content-clicks/charts
```

#### Response (200 OK)

```json
{
  "totalClicks": 45231,
  "topContent": [
    { "contentCode": "homepage-banner", "clicks": 1547 },
    { "contentCode": "featured-article", "clicks": 1234 }
  ],
  "clicksByDay": {
    "2026-04-21": 1250,
    "2026-04-22": 1432
  },
  "clicksByLanguage": {
    "en": 28000,
    "fr": 12000,
    "es": 5231
  }
}
```

---

## Authentication

Ensure that all requests are authenticated using an **API key** or **OAuth token**, depending on your API access level. Include the token in the request header:

```http
Authorization: Bearer your_api_token_here
```

For **open source** deployments, you can configure authentication to match your security requirements.

## Error Handling

Common HTTP response codes include:

| Status Code | Description                          |
|-------------|--------------------------------------|
| 400         | Bad Request – Invalid input data     |
| 401         | Unauthorized – Authentication failure|
| 404         | Not Found – Resource not found       |
| 500         | Internal Server Error                |

## i18n and Multilingual Support

With Nodify's **i18n** capabilities, content clicks can be tracked per language. This allows you to:

- Compare engagement across different language versions of the same content
- Optimize multilingual SEO strategies
- Understand which markets are most active

Example tracking for multilingual content:

```http
PATCH /v0/content-clicks/contentCode/about-us?lang=fr
```

## Use Cases

| Use Case                          | How Content Clicks Help                          |
|-----------------------------------|--------------------------------------------------|
| A/B testing                       | Compare click rates between content variants    |
| SEO optimization                  | Identify which pages attract the most clicks    |
| User engagement analysis          | Measure interaction with CTAs and banners       |
| Content performance dashboard     | Build real-time analytics visualizations        |
| Multilingual site analytics       | Track clicks per language using i18n            |

## Benefits

- **Real-time tracking** – Know instantly when content is clicked
- **Easy integration** – Simple REST API calls from any frontend
- **Open source** – Full control over your data and infrastructure
- **Java-based backend** – Reliable, performant, and enterprise-ready
- **i18n ready** – Track clicks across multiple languages out of the box
- **Analytics endpoints** – Get aggregated statistics without additional tools

## Conclusion

Using this API, you can effectively track, retrieve, and manage content clicks within **Nodify Headless CMS** — an **open source**, **Java**-based platform with a powerful **API** and **i18n** support. Gain valuable insights into user interactions, optimize your content strategy, and build engaging digital experiences.


#Nodify #HeadlessCMS #OpenSource #Java #API #i18n #ContentClicks #Analytics #UserEngagement #SEO #Multilingual #RESTAPI #ContentTracking #WebAnalytics
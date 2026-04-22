# Understanding Content Displays in Nodify Headless CMS

## Introduction

**Nodify Headless CMS** (an **open source** solution built with **Java**) automatically tracks content displays whenever a GET request is made to any content, regardless of its type — whether **JSON**, **HTML**, **CSS**, **XML**, JavaScript, or images. This feature provides valuable insights into content usage and user interactions through a dedicated dashboard, helping you optimize your **SEO** and content strategy.

With built-in **i18n** (internationalization) support, you can also track content displays across different language versions of the same content.

## How Content Displays Work

Each time a content item is accessed via a GET request, the system automatically logs the display event. This tracking mechanism allows you to monitor how frequently content is viewed and analyze user engagement effectively — all without writing additional code.

### Key Features:

- **Automated Tracking**: Every GET request triggers a content display entry automatically.
- **Dashboard Monitoring**: View real-time statistics on content displays through an intuitive interface.
- **Flexible API Endpoints**: Retrieve and manage display entries programmatically using Nodify's REST API.
- **i18n Ready**: Track displays per language for multilingual content.
- **Open Source Transparency**: Review and customize the tracking logic to fit your needs.

## API Endpoints for Content Display Management

All endpoints are relative to the base URL:

```
https://api.nodifycms.com/v0/content-displays
```

### 1. Retrieve a Content Display by Content Code

```http
GET /v0/content-displays/contentCode/{code}
```

Fetches the display entry associated with a specific content code.

**Example Request:**
```http
GET /v0/content-displays/contentCode/homepage-banner
```

**Example Response (200 OK):**
```json
{
  "id": "123",
  "contentCode": "homepage-banner",
  "displayCount": 1547,
  "lastDisplayedAt": "2026-04-22T14:30:00Z",
  "language": "en"
}
```

### 2. Increment Display Count for a Content Code

```http
PATCH /v0/content-displays/contentCode/{code}
```

Manually increments the display count of a specific content code. Useful for batch operations or syncing external data.

**Example Request:**
```http
PATCH /v0/content-displays/contentCode/featured-article
```

**Example Response (200 OK):**
```json
{
  "message": "Display count incremented successfully",
  "contentCode": "featured-article",
  "newDisplayCount": 892
}
```

### 3. Retrieve All Content Display Entries

```http
GET /v0/content-displays
```

Returns a list of all recorded content display entries.

**Example Response (200 OK):**
```json
[
  {
    "id": "123",
    "contentCode": "homepage-banner",
    "displayCount": 1547
  },
  {
    "id": "456",
    "contentCode": "footer-links",
    "displayCount": 892
  }
]
```

### 4. Retrieve a Content Display by ID

```http
GET /v0/content-displays/id/{id}
```

Fetches a specific content display entry by its unique ID.

**Example Request:**
```http
GET /v0/content-displays/id/123
```

**Example Response (200 OK):**
```json
{
  "id": "123",
  "contentCode": "homepage-banner",
  "displayCount": 1547,
  "lastDisplayedAt": "2026-04-22T14:30:00Z"
}
```

### 5. Delete a Content Display Entry by ID

```http
DELETE /v0/content-displays/id/{id}
```

Removes a specific content display entry. Useful for data cleanup or resetting counters.

**Example Request:**
```http
DELETE /v0/content-displays/id/123
```

**Response:** `204 No Content`

### 6. Retrieve Content Display Statistics

```http
GET /v0/content-displays/charts
```

Provides aggregated statistics and insights on content displays, perfect for dashboards and reporting.

**Example Response (200 OK):**
```json
{
  "totalDisplays": 45231,
  "topContent": [
    { "contentCode": "homepage-banner", "displays": 1547 },
    { "contentCode": "featured-article", "displays": 1234 }
  ],
  "displaysByDay": {
    "2026-04-21": 1250,
    "2026-04-22": 1432
  },
  "displaysByLanguage": {
    "en": 28000,
    "fr": 12000,
    "es": 5231
  },
  "displaysByContentType": {
    "html": 25000,
    "json": 15000,
    "css": 3000,
    "image": 2231
  }
}
```

## Authentication

All API requests require authentication using an **API key** or **OAuth token**. Include the token in your request headers:

```http
Authorization: Bearer your_api_token_here
```

As an **open source** CMS, Nodify allows you to configure authentication methods to match your security requirements.

## Monitoring Display Statistics

The Nodify Headless CMS dashboard integrates these APIs to provide real-time analytics, allowing administrators to:

- **Track content popularity** – Identify which content items receive the most views
- **Identify trends** – Spot patterns in content access over time
- **Optimize content delivery** – Make data-driven decisions based on user interaction
- **Measure SEO impact** – Correlate display counts with search engine rankings
- **Analyze multilingual performance** – Compare display counts across different languages using i18n

## Use Cases

| Use Case                          | How Content Displays Help                           |
|-----------------------------------|-----------------------------------------------------|
| SEO performance monitoring        | Track which pages attract the most views           |
| Content audit                     | Identify underperforming content for improvement   |
| Multilingual analytics            | Compare engagement across language versions (i18n) |
| Real-time dashboard               | Build live visualizations of content popularity    |
| API-driven reporting              | Export data to external analytics tools            |
| A/B testing                       | Measure view counts for different content variants |

## Benefits

- **Zero configuration** – Automatic tracking without additional code
- **Real-time insights** – Know immediately when content is viewed
- **Flexible API** – Integrate with any frontend or analytics platform
- **Open source** – Full transparency and customization options
- **Java-based backend** – Enterprise-grade performance and reliability
- **i18n support** – Track displays across multiple languages seamlessly
- **Multi-format tracking** – Works with JSON, HTML, CSS, XML, images, and more

## Conclusion

Nodify's automatic content display tracking offers valuable insights into content usage patterns. By leveraging the provided **REST API** endpoints, developers and administrators can efficiently manage and analyze content displays to enhance user engagement and optimize content strategy.

As an **open source**, **Java**-based **headless CMS** with powerful **API** capabilities and native **i18n** support, Nodify gives you complete control over your content analytics — whether you're building a simple blog or an enterprise-grade multilingual platform.


#Nodify #HeadlessCMS #OpenSource #Java #API #i18n #ContentDisplays #Analytics #UserEngagement #SEO #Multilingual #RESTAPI #ContentTracking #WebAnalytics #RealTimeAnalytics #ContentStrategy
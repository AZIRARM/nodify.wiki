# Using Nodify Headless CMS for User Feedback

**Collect, manage, and analyze user feedback across all your content**

---

## Introduction

**Nodify Headless CMS** (an **open source**, **Java**-based platform with native **i18n** support and a powerful **API**) offers a native, integrated function for managing **user feedback**. Each content item — regardless of type (HTML, JSON, image, file, etc.) — can have its own set of feedback entries, making it a powerful tool for collecting and managing user insights.

Whether you're running a blog, an e-commerce site, or a content-heavy application, gathering user feedback helps you:
- **Improve content quality** based on real user opinions
- **Measure engagement** through ratings and comments
- **Build trust** by showing authentic user reviews
- **Make data-driven decisions** with aggregated statistics

---

## Feedback API Overview

Nodify Headless CMS provides a comprehensive suite of **RESTful API endpoints** for managing user feedback. These endpoints allow you to **create**, **retrieve**, and **delete** feedback entries programmatically.

### Complete Endpoint Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/v0/feedbacks` | Retrieve all feedback entries |
| **POST** | `/v0/feedbacks` | Save a new feedback entry |
| **GET** | `/v0/feedbacks/verified/{verified}` | Retrieve feedback by verification status (true/false) |
| **GET** | `/v0/feedbacks/userId/{userId}` | Retrieve feedback by user ID |
| **GET** | `/v0/feedbacks/id/{id}` | Retrieve a single feedback entry by ID |
| **DELETE** | `/v0/feedbacks/id/{id}` | Delete a feedback entry by ID |
| **GET** | `/v0/feedbacks/evaluation/{evaluation}` | Retrieve feedback by evaluation score (e.g., 1-5) |
| **GET** | `/v0/feedbacks/contentCode/{code}` | Retrieve all feedback for a specific content item |
| **GET** | `/v0/feedbacks/charts` | Retrieve aggregated feedback statistics |

---

## How to Use the Feedback API

### 1. Retrieving All Feedback

To get all feedback entries, send a GET request to:

```http
GET /v0/feedbacks
Authorization: Bearer YOUR_API_KEY
```

**Response Example (200 OK):**
```json
[
  {
    "id": "fb_001",
    "userId": "user123",
    "contentCode": "blog-456",
    "evaluation": 5,
    "feedback": "Great content! Very informative.",
    "verified": false,
    "createdAt": 1703260800000
  },
  {
    "id": "fb_002",
    "userId": "user456",
    "contentCode": "blog-789",
    "evaluation": 4,
    "feedback": "Well written, would recommend.",
    "verified": true,
    "createdAt": 1703347200000
  }
]
```

---

### 2. Submitting New Feedback

To save a new feedback entry, use the POST endpoint. This endpoint expects a JSON body with the feedback details.

**Example Request:**
```http
POST /v0/feedbacks
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
{
  "userId": "user123",
  "contentCode": "blog-456",
  "evaluation": 5,
  "feedback": "Great content! Very informative.",
  "verified": false
}
```

**Response (201 Created):**
```json
{
  "id": "fb_001",
  "userId": "user123",
  "contentCode": "blog-456",
  "evaluation": 5,
  "feedback": "Great content! Very informative.",
  "verified": false,
  "createdAt": 1703260800000
}
```

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `userId` | string | Yes | Unique identifier of the user submitting feedback |
| `contentCode` | string | Yes | Code of the content item being rated |
| `evaluation` | integer | Yes | Rating score (typically 1-5) |
| `feedback` | string | No | Optional comment or review text |
| `verified` | boolean | No | Whether the feedback has been verified (default: false) |

---

### 3. Retrieving Feedback by Specific Criteria

#### By Verification Status

Use `/v0/feedbacks/verified/{verified}` to retrieve either verified or unverified feedback.

```http
GET /v0/feedbacks/verified/true
```

**Use case:** Moderators can review unverified feedback before publishing it publicly.

#### By User ID

Use `/v0/feedbacks/userId/{userId}` to get feedback associated with a specific user.

```http
GET /v0/feedbacks/userId/user123
```

**Use case:** Show a user their own feedback history or prevent duplicate submissions.

#### By Feedback ID

Use `/v0/feedbacks/id/{id}` to retrieve a particular feedback entry.

```http
GET /v0/feedbacks/id/fb_001
```

#### By Evaluation Score

Use `/v0/feedbacks/evaluation/{evaluation}` to get all feedback entries with a specific evaluation score.

```http
GET /v0/feedbacks/evaluation/5
```

**Use case:** Find your highest-rated content or identify low-rated content that needs improvement.

#### By Content Code

Use `/v0/feedbacks/contentCode/{code}` to retrieve all feedback related to a particular content item.

```http
GET /v0/feedbacks/contentCode/blog-456
```

**Response Example:**
```json
[
  {
    "userId": "user123",
    "evaluation": 5,
    "feedback": "Great content! Very informative."
  },
  {
    "userId": "user789",
    "evaluation": 4,
    "feedback": "Very helpful, thanks!"
  }
]
```

**Use case:** Display all reviews and ratings for a specific blog post, product, or article.

---

### 4. Deleting Feedback

If you need to remove a feedback entry (e.g., spam, inappropriate content), use the DELETE endpoint:

```http
DELETE /v0/feedbacks/id/{id}
Authorization: Bearer YOUR_API_KEY
```

**Response:** `204 No Content`

---

### 5. Viewing Feedback Statistics

To gain insights into overall feedback trends, use:

```http
GET /v0/feedbacks/charts
Authorization: Bearer YOUR_API_KEY
```

**Response Example (200 OK):**
```json
{
  "totalFeedbacks": 152,
  "averageEvaluation": 4.2,
  "verifiedCount": 120,
  "unverifiedCount": 32,
  "evaluationDistribution": {
    "1": 5,
    "2": 8,
    "3": 15,
    "4": 45,
    "5": 79
  },
  "topContent": [
    { "contentCode": "blog-456", "averageRating": 4.8, "feedbackCount": 24 },
    { "contentCode": "product-789", "averageRating": 4.5, "feedbackCount": 31 }
  ],
  "feedbackByDay": {
    "2026-04-20": 12,
    "2026-04-21": 18,
    "2026-04-22": 23
  }
}
```

**Use case:** Build dashboards, track engagement trends, and identify your best-performing content.

---

## Practical Use Cases

### 1. Enhancing Content Quality

By integrating the feedback API into your content platform, you can allow users to rate and comment on every piece of content.

**Implementation example:**
```javascript
// Submit feedback from a blog post
async function submitFeedback(contentCode, rating, comment) {
  const response = await fetch('/v0/feedbacks', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': 'Bearer YOUR_API_KEY'
    },
    body: JSON.stringify({
      userId: getCurrentUserId(),
      contentCode: contentCode,
      evaluation: rating,
      feedback: comment,
      verified: false
    })
  });
  return response.json();
}
```

**Benefits:**
- Identify high-quality content
- Pinpoint areas needing improvement
- Build user trust through transparent reviews

---

### 2. Personalized User Experiences

Feedback tied to user IDs enables personalized content recommendations.

**Implementation example:**
```javascript
// Get user's past feedback to personalize recommendations
async function getUserPreferences(userId) {
  const response = await fetch(`/v0/feedbacks/userId/${userId}`);
  const feedbacks = await response.json();
  
  // Analyze high-rated content categories
  const preferredCategories = extractCategories(feedbacks.filter(f => f.evaluation >= 4));
  return recommendContent(preferredCategories);
}
```

**Benefits:**
- Content recommendations based on user preferences
- Follow-up actions based on individual responses
- Personalized email campaigns

---

### 3. Monitoring Engagement

The feedback statistics endpoint provides valuable insights into user engagement.

**Implementation example:**
```javascript
// Display average rating for a content item
async function displayAverageRating(contentCode) {
  const response = await fetch(`/v0/feedbacks/contentCode/${contentCode}`);
  const feedbacks = await response.json();
  
  const avgRating = feedbacks.reduce((sum, f) => sum + f.evaluation, 0) / feedbacks.length;
  console.log(`Average rating: ${avgRating.toFixed(1)} / 5 (${feedbacks.length} reviews)`);
}
```

**Benefits:**
- Monitor content strategy success
- Make data-driven decisions
- Track engagement over time

---

### 4. Moderation Workflow

Use the verification flag to implement a moderation workflow:

```javascript
// Moderator approves feedback
async function verifyFeedback(feedbackId) {
  // First, retrieve the feedback
  const feedback = await fetch(`/v0/feedbacks/id/${feedbackId}`);
  const data = await feedback.json();
  
  // Update with verified = true
  await fetch(`/v0/feedbacks/id/${feedbackId}`, {
    method: 'PUT',
    body: JSON.stringify({ ...data, verified: true })
  });
}
```

**Benefits:**
- Prevent spam and inappropriate content
- Ensure quality before public display
- Maintain community standards

---

## Integration with Frontend Frameworks

### React Example

```jsx
function FeedbackForm({ contentCode }) {
  const [rating, setRating] = useState(5);
  const [comment, setComment] = useState('');
  const [submitted, setSubmitted] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    await fetch('/v0/feedbacks', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        userId: localStorage.getItem('userId'),
        contentCode,
        evaluation: rating,
        feedback: comment,
        verified: false
      })
    });
    setSubmitted(true);
  };

  return (
    <form onSubmit={handleSubmit}>
      <select value={rating} onChange={(e) => setRating(e.target.value)}>
        {[1,2,3,4,5].map(r => <option key={r}>{r} stars</option>)}
      </select>
      <textarea value={comment} onChange={(e) => setComment(e.target.value)} />
      <button type="submit">Submit Feedback</button>
      {submitted && <p>Thank you for your feedback!</p>}
    </form>
  );
}
```

### Vue.js Example

```vue
<template>
  <div class="feedback">
    <div class="rating">
      <span v-for="star in 5" @click="setRating(star)">
        {{ star <= rating ? '★' : '☆' }}
      </span>
    </div>
    <textarea v-model="comment" placeholder="Your comments..."></textarea>
    <button @click="submitFeedback">Submit</button>
  </div>
</template>

<script>
export default {
  props: ['contentCode'],
  data() {
    return { rating: 5, comment: '' };
  },
  methods: {
    async submitFeedback() {
      await fetch('/v0/feedbacks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          userId: this.$store.state.userId,
          contentCode: this.contentCode,
          evaluation: this.rating,
          feedback: this.comment
        })
      });
      alert('Feedback submitted!');
    }
  }
};
</script>
```

---

## Best Practices

| Practice | Description |
| :--- | :--- |
| **Authenticate requests** | Always include API keys or user tokens in your requests |
| **Validate user input** | Sanitize feedback text to prevent XSS attacks |
| **Implement rate limiting** | Prevent spam by limiting submissions per user/content |
| **Use verification** | Moderate feedback before displaying publicly |
| **Cache statistics** | Reduce API calls by caching `/charts` responses |
| **Handle errors gracefully** | Show user-friendly messages for API errors |

---

## Error Handling

| Status Code | Description | Action |
| :--- | :--- | :--- |
| **200** | Success | Process response normally |
| **201** | Created | Feedback successfully saved |
| **400** | Bad Request | Check request body format |
| **401** | Unauthorized | Verify API key or authentication |
| **404** | Not Found | Feedback ID or content code does not exist |
| **500** | Internal Server Error | Retry or contact support |

---

## Conclusion

**Nodify Headless CMS's** feedback API offers a flexible and powerful way to manage user feedback across your content. As an **open source**, **Java**-based platform with native **i18n** support and a robust **API**, Nodify provides everything you need to:

- ✅ **Create** feedback entries with ratings and comments
- ✅ **Retrieve** feedback by user, content, score, or verification status
- ✅ **Delete** inappropriate or spam feedback
- ✅ **Analyze** trends with aggregated statistics

Integrate these endpoints into your application to build a dynamic and responsive feedback system that empowers your users and drives continuous improvement.

**Happy coding!** 🚀


#Nodify #HeadlessCMS #UserFeedback #FeedbackAPI #Ratings #Comments #OpenSource #Java #API #RESTAPI #ContentManagement #UserEngagement #ContentQuality #Analytics #CustomerReviews #ProductRatings #WebDevelopment #Moderation #FeedbackSystem #UserInsights #NodifyCMS
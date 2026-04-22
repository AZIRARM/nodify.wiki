# Using Nodify Headless CMS with Modern Frameworks

**Integrate Nodify seamlessly with Angular, React, Next.js, Spring Boot, and more using REST API or official SDKs**

---

## Introduction

**Nodify** is a flexible **open source**, **Java**-based **headless CMS** that exposes your content through a **REST API**, making it easy to integrate with modern frontend frameworks like **Angular**, **React**, **Next.js**, or backend applications like **Spring Boot**. With native **i18n** support and a powerful API, Nodify becomes the perfect content backend for any modern application.

In addition to the raw REST API, Nodify provides **official client SDKs** for popular programming languages, saving you time and reducing boilerplate code.

This guide will walk you through:
1. **How to fetch content by node code or slug**
2. **How to retrieve only the content you need**
3. **Using official SDKs (PHP, Python, Node.js, Java/Kotlin)**
4. **Integration examples with popular frameworks**
5. **Best practices for using a reverse proxy (NGINX)**

---

## 1. Fetching Content via the REST API

Nodify's **REST API** allows you to access content in different ways, giving you complete control over what data you retrieve.

### 1.1 Fetch a Full Node by Its Code

If you know the **node code**, you can directly retrieve the full node, its children, and all associated content.

**Example request:**
```http
GET /api/nodes/{nodeCode}
Authorization: Bearer YOUR_API_KEY
```

### 1.2 Fetch by Slug (Including All Child Nodes and Content)

If you prefer to fetch using a **slug** (SEO-friendly URL), Nodify will return:

- The main node matching the slug
- All child nodes
- All node content for each node

**Example request:**
```http
GET /api/nodes/by-slug/{slug}
Authorization: Bearer YOUR_API_KEY
```

---

## 2. Retrieving Only the Content (Payload Only)

In some cases, you may only need the **content itself** without extra node metadata. Nodify supports this via the `payloadOnly=true` query parameter.

### By Node Code:
```http
GET /api/nodes/{nodeCode}?payloadOnly=true
```

### By Slug:
```http
GET /api/nodes/by-slug/{slug}?payloadOnly=true
```

**Use case:** Lightweight frontend apps where you just want the data for rendering — no extra metadata needed.

---

## 3. Official SDKs (Clients) for Nodify

Nodify provides **official client libraries** that wrap the REST API, offering a more developer-friendly experience with built-in error handling, connection pooling, and **duplex communication** support.

### Available SDKs

| Language | Repository | Features |
| :--- | :--- | :--- |
| **Java / Kotlin** | [nodify-clients/java](https://github.com/AZIRARM/nodify-clients/tree/main/java) | Full API, duplex support, JVM native |
| **Python** | [nodify-clients/python](https://github.com/AZIRARM/nodify-clients/tree/main/python) | Full API, async support, duplex |
| **Node.js** | [nodify-clients/nodejs](https://github.com/AZIRARM/nodify-clients/tree/main/nodejs) | Full API, WebSocket duplex |
| **PHP** | [nodify-php-client](https://github.com/AZIRARM/nodify-php-client) | Full API, Composer ready, duplex |

> 📚 **For detailed installation instructions, configuration options, and complete API references, please refer to the official client documentation available in each repository.**

---

## 4. Integrating with Frontend Frameworks (REST API)

Here are quick integration examples using the raw REST API.

### 4.1 Angular (TypeScript + HttpClient)

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ContentService {
  constructor(private http: HttpClient) {}

  getContentByNodeCode(nodeCode: string) {
    return this.http.get<any>(
      `/cms/api/nodes/${nodeCode}?payloadOnly=true`
    );
  }

  getContentBySlug(slug: string) {
    return this.http.get<any>(
      `/cms/api/nodes/by-slug/${slug}?payloadOnly=true`
    );
  }
}

// Usage in component
this.contentService.getContentBySlug('welcome').subscribe(data => {
  this.pageContent = data;
});
```

---

### 4.2 React (JavaScript + Fetch API)

```jsx
import { useState, useEffect } from 'react';

function BlogPost({ slug }) {
  const [content, setContent] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(`/cms/api/nodes/by-slug/${slug}?payloadOnly=true`)
      .then(res => res.json())
      .then(data => {
        setContent(data);
        setLoading(false);
      });
  }, [slug]);

  if (loading) return <div>Loading...</div>;

  return (
    <article>
      <h1>{content.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: content.content }} />
    </article>
  );
}

export default BlogPost;
```

---

### 4.3 Next.js (Server-Side Rendering)

```javascript
// pages/blog/[slug].js
export async function getStaticProps({ params }) {
  const res = await fetch(
    `${process.env.CMS_URL}/api/nodes/by-slug/${params.slug}?payloadOnly=true`,
    { headers: { 'Authorization': `Bearer ${process.env.CMS_API_KEY}` } }
  );
  
  const content = await res.json();
  
  return { props: { content } };
}

function BlogPost({ content }) {
  return (
    <article>
      <h1>{content.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: content.content }} />
    </article>
  );
}

export default BlogPost;
```

---

### 4.4 Spring Boot (Java + WebClient)

```java
@Service
public class NodifyContentService {
    
    private final WebClient webClient;
    
    public NodifyContentService(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder
            .baseUrl("https://cms.example.com")
            .defaultHeader("Authorization", "Bearer YOUR_API_KEY")
            .build();
    }
    
    public Mono<String> getContentBySlug(String slug) {
        return webClient.get()
            .uri("/api/nodes/by-slug/{slug}?payloadOnly=true", slug)
            .retrieve()
            .bodyToMono(String.class);
    }
}
```

---

### 4.5 Vue.js

```vue
<template>
  <div>
    <div v-if="loading">Loading...</div>
    <article v-else>
      <h1>{{ content.title }}</h1>
      <div v-html="content.content"></div>
    </article>
  </div>
</template>

<script>
export default {
  data() {
    return { content: null, loading: true };
  },
  async created() {
    const slug = this.$route.params.slug;
    const response = await fetch(`/cms/api/nodes/by-slug/${slug}?payloadOnly=true`);
    this.content = await response.json();
    this.loading = false;
  }
};
</script>
```

---

## 5. Using a Reverse Proxy (Recommended)

For **security**, **caching**, and **flexibility**, it's highly recommended to call Nodify through a **reverse proxy** instead of directly hitting the CMS endpoint from your client apps.

### Benefits of a Reverse Proxy

| Benefit | Description |
| :--- | :--- |
| **Hide CMS base URL** | Keep your CMS endpoint private from the public |
| **Apply authentication** | Centralize API key management at proxy level |
| **Rate limiting** | Protect your CMS from abuse |
| **Cache content** | Reduce load on CMS with HTTP caching |
| **Response transformation** | Modify or sanitize responses before sending to clients |
| **SSL termination** | Handle HTTPS at proxy level |

### NGINX Configuration Example

```nginx
server {
    listen 80;
    server_name your-frontend.com;

    location /cms/ {
        proxy_pass https://cms.example.com/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Optional: cache successful responses for 5 minutes
        proxy_cache_valid 200 5m;
    }
}
```

### After Proxy Configuration

Your frontend can now call:

```http
GET /cms/api/nodes/HOMEPAGE?payloadOnly=true
```

Instead of:

```http
GET https://cms.example.com/api/nodes/HOMEPAGE?payloadOnly=true
```

---

## Summary

| Key Takeaway | Description |
| :--- | :--- |
| **Node code or slug** | Use either to fetch full nodes and their content |
| **`payloadOnly=true`** | Append to get content only (no metadata) — ideal for frontend rendering |
| **Official SDKs** | Use PHP, Python, Node.js, or Java/Kotlin clients — see repository documentation |
| **Framework integration** | Easily integrate with Angular, React, Next.js, Vue, Svelte, or Spring Boot using standard HTTP clients |
| **Reverse proxy** | Always route requests through NGINX or Apache for security and performance |

With this approach, **Nodify** becomes a versatile, scalable, and secure content backend for all your modern applications — whether you're building a blog, e-commerce site, mobile app, or enterprise platform.

> 📚 **For more information on official SDKs, including installation, configuration, and code examples, please refer to the documentation in each client repository.**


#Nodify #HeadlessCMS #OpenSource #Java #API #RESTAPI #React #Nextjs #Angular #Vuejs #SpringBoot #ReverseProxy #Nginx #WebDevelopment #FrontendIntegration #SSR #SSG #Jamstack #ContentDelivery #SDK #PHP #Python #NodeJS #Kotlin
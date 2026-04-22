# SEO Guide: Adding Slugs to Nodes and Content in Nodify Headless CMS

**Nodify Headless CMS** (an **open source** solution built with **Java**) allows you to assign human-readable, SEO-friendly URLs — called **slugs** — to any node or piece of content. Perfect for projects requiring a powerful **API** and **internationalization (i18n)** support.

## 🚀 What Is a Slug?

A "slug" is a simplified string used in URLs to identify a resource in a readable way. For example:

```
https://yourdomain.com/blog/how-to-add-slugs
```

Here, `how-to-add-slugs` is the slug.

With **Nodify**, you can add slugs to any type of content, including:
- 🖼️ Images
- 📄 Files
- 🧩 JavaScript files
- 🎨 HTML / CSS content
- ⚙️ Custom data nodes

## 🛠️ How to Add a Slug (Step by Step)

### 1. Open the Node or Content Item
Navigate to the item (node or content) you wish to edit (blog post, image, script, etc.).

### 2. Locate the "Slug" Field
In the editing form, look for a section labeled:
> 🔗 Slug (Custom URL)

### 3. Enter Your Desired Slug
Input a unique, URL-safe string that represents the content. Examples:
- `homepage-banner`
- `team-photo-2025`
- `global-styles.css`
- `load-interactions.js`

Nodify automatically validates the slug to prevent conflicts.

### 4. Save the Node
Click "Save" or "Publish". The content will now be accessible via:

```
https://yourdomain.com/{slug}
```

## 🔄 Updating or Replacing Slugs
- Ensure no other node is using the same slug.
- Update any external references or internal links that relied on the old slug.

## 🌍 Multilingual Support (i18n) for Better SEO

For a **headless CMS** with **i18n** capabilities, consider using language prefixes in your slugs:

```
/en/about-us
/fr/a-propos
/es/acerca-de
```

This significantly improves international SEO and user experience.

## ⚙️ Reverse Proxy Compatibility (NGINX)

> **Note:** The slug feature can be ignored if you decide to run Nodify behind a **reverse proxy** like **NGINX**.

When using a reverse proxy, you may choose to handle URL rewriting and routing directly at the proxy level instead of relying on Nodify's internal slug system. This is particularly useful when:

- You already have complex NGINX rewrite rules in place
- You want to maintain legacy URL structures
- You need to route traffic to multiple backend services

**Example NGINX configuration:**

```nginx
location / {
    proxy_pass http://nodify-backend:8080;
    # URL rewriting at proxy level instead of using slugs
    rewrite ^/old-blog/(.*)$ /content/$1 break;
}
```

In such cases, you can simply disable or ignore Nodify's slug field and manage all URL logic through your reverse proxy.

## 🧩 Use Cases

| Content Type      | Example Slug              | Example URL                                |
|-------------------|---------------------------|--------------------------------------------|
| Blog Article      | `introducing-nodify`      | `/introducing-nodify`                      |
| Image             | `logo-2025`               | `/logo-2025`                               |
| JavaScript File   | `app-init.js`             | `/app-init.js`                             |
| CSS File          | `main-theme.css`          | `/main-theme.css`                          |
| Custom Node       | `about-us`                | `/about-us`                                |

## ✅ Benefits

- Better SEO (search engine optimization)
- Improved UX (user experience)
- Easier to reference and share
- Unified approach across all content types
- Native **API** support for retrieving content by slug
- Built-in **i18n** for multilingual projects
- Flexible deployment behind **NGINX** or other reverse proxies

## 🧠 Pro Tip

Combine slugs with Nodify's **Java API** to programmatically generate or retrieve content by slug. For **open source** contributors, slug handling logic is fully customizable. And remember — if you prefer to manage routing at the proxy level with NGINX, you can safely ignore the slug feature.

## 🏁 Conclusion

With **Nodify Headless CMS** — an **open source**, **Java**-based solution with a flexible **API** and **i18n** support — you don't need to be a developer to configure clean URLs. Just assign a slug via the admin panel. Whether it's a blog post, an image, or a script file, every piece of content can have a friendly, memorable, and SEO-optimized address. Alternatively, you can bypass this feature entirely and handle URL routing through a reverse proxy like NGINX.


#nodify #headlesscms #opensource #java #api #i18n #multilingual #nodifycms #slug #customurl #friendlyurl #seofriendly #cmsrouting #contentmanagement #nodifytutorial #nodifyguide #webdevelopment #seo #contentoptimization #moderncms #urlslug #slugimage #slugfile #nginx #reverseproxy
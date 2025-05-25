

# Adding Slugs to Nodes and Content in Nodify Headless CMS

In Nodify Headless CMS, you can assign human-readable, SEO-friendly URLs — known as slugs — to any node or piece of content. This allows for clean, memorable, and easy-to-share URLs across your application.

## 🚀 What Is a Slug?

A "slug" is a simplified string that is typically used in URLs to identify a resource in a readable way. For example:

```

[https://yourdomain.com/blog/how-to-add-slugs](https://yourdomain.com/blog/how-to-add-slugs)

```

Here, `how-to-add-slugs` is the slug for a blog post.

Nodify allows you to add slugs not only to pages and articles but to any type of content, including:

- 🖼️ Images  
- 📄 Files  
- 🧩 JavaScript files  
- 🎨 HTML / CSS content  
- ⚙️ Custom data nodes  

## 🛠️ How to Add a Slug

Adding a slug is a straightforward process in the Nodify admin interface. Here's how to do it:

### 1. Open the Node or Content Item

Navigate to the item (node or content) you wish to edit. This can be a blog post, image, script, custom HTML block, etc.

### 2. Locate the "Slug" Field

In the editing form, look for a section usually labeled something like:

> 🔗 Slug (Sexy URL)

This field is where you define the custom URL path.

### 3. Enter Your Desired Slug

Input a unique, URL-safe string that represents the content. For example:

- `homepage-banner`
- `team-photo-2025`
- `global-styles.css`
- `load-interactions.js`

Nodify will automatically validate the slug to ensure there are no conflicts.

### 4. Save the Node

Click "Save" or "Publish" to persist your changes. The content will now be accessible via:

```

[[https://yourdomain.com/{slug}](https://yourdomain.com/%7Bslug%7D)](https://yourdomain.com/{slug})

```

## 🔄 Updating or Replacing Slugs

If you change a slug later:

- Make sure no other node is using the same slug.
- Update any external references or internal links that relied on the old slug.

## 🧩 Use Cases

| Content Type      | Example Slug         | Example URL                                      |
|-------------------|----------------------|--------------------------------------------------|
| Blog Article      | `introducing-nodify` | `/introducing-nodify`                           |
| Image             | `logo-2025`          | `/logo-2025`                                    |
| JavaScript File   | `app-init.js`        | `/app-init.js`                                  |
| CSS File          | `main-theme.css`     | `/main-theme.css`                               |
| Custom Node       | `about-us`           | `/about-us`                                     |

## ✅ Benefits

- Better SEO
- Improved UX
- Easier to reference and share
- Unified approach across content types

## 🧠 Pro Tip

If you have multilingual content, consider using language prefixes in your slugs:

```

/en/about-us
/fr/a-propos

```

## 🏁 Conclusion

With Nodify Headless CMS, you don’t need to be a developer to configure clean URLs. Just assign a slug via the admin panel — and you’re done. Whether it's a blog post, an image, or a script file, every piece of content can have a friendly, memorable address.


## Tags
#nodify  
#headlesscms  
#nodifycms  
#slug  
#customurl  
#friendlyurl  
#seofriendly  
#cmsrouting  
#contentmanagement  
#nodifytutorial  
#nodifyguide  
#webdevelopment  
#seo  
#contentoptimization  
#moderncms  
#urlslug  
#slugimage  
#slugfile 




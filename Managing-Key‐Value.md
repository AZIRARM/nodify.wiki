# Managing Key-Value Pairs in Nodify Headless CMS Templating System

## Introduction

Key-value pairs allow dynamic data insertion within content. In **Nodify Headless CMS** (an **open source**, **Java**-based platform), values are accessible using the `$value(KEY)` syntax, making it easy to reuse predefined data across different templates, nodes, and multilingual (**i18n**) content.

This system is particularly useful for:
- Storing configuration settings
- Managing user-specific data
- Creating reusable content snippets
- Building dynamic templates without hardcoding values

---

## Creating Key-Value Pairs

Key-value pairs can be created in two ways:

### 1. From a Content Item
Click on the **"Values"** option within the content editor to define key-value pairs specific to that content.

### 2. From a Node
Click the **"Values"** button on a specific node to define key-value pairs that can be inherited by all child contents.

### Structure of a Key-Value Pair

| Field | Description | Example |
| :--- | :--- | :--- |
| **Key** | Unique identifier for the value | `SITE_NAME`, `CONTACT_EMAIL` |
| **Value** | Associated data (text, numbers, links, JSON) | `My Awesome Site`, `admin@example.com` |

### Example Creation

```json
{
  "key": "PROMO_CODE",
  "value": "WELCOME2025"
}
```

---

## Accessing Key-Value Pairs

A value is accessible within a content item if:

1. It is defined **directly in that content item** (highest priority)
2. It exists in **one of its parent nodes** (inherited)

### Priority Rules (Inheritance)

```
Content-level value > Parent node value > Grandparent node value
```

If multiple values share the same key, the one defined **closest to the content** (lowest in the hierarchy) takes priority.

### Example Usage in Templates

```html
<!-- Basic usage -->
<p>Welcome, $value(USERNAME)!</p>
<p>Your current plan: $value(USER_PLAN)</p>

<!-- With fallback -->
<p>Contact us at: $value(CONTACT_EMAIL, default@example.com)</p>

<!-- In attributes -->
<a href="$value(SUPPORT_LINK)">Get Support</a>

<!-- With HTML content -->
<div class="$value(CSS_CLASS)">$value(BANNER_HTML)</div>
```

---

## Use Cases for Key-Value Pairs

| Use Case | Example Key | Example Value | Benefit |
| :--- | :--- | :--- | :--- |
| **Site configuration** | `SITE_URL` | `https://mysite.com` | Centralized settings |
| **Contact information** | `SUPPORT_EMAIL` | `support@company.com` | Easy updates across all pages |
| **SEO metadata** | `DEFAULT_META_DESC` | `Best products online` | Consistent meta tags |
| **Design tokens** | `PRIMARY_COLOR` | `#3498db` | Brand consistency |
| **Multilingual labels** | `BTN_SUBMIT` | `Submit / Envoyer` | i18n-ready content |
| **API endpoints** | `API_BASE_URL` | `https://api.example.com/v1` | Centralized configuration |
| **Feature flags** | `ENABLE_NEW_FEATURE` | `true` | Toggle functionality |

---

## Managing Values Across Nodes

### Inheritance Example

**Parent Node (Global Settings):**
```
Key: COMPANY_NAME → Value: "Acme Inc."
Key: SUPPORT_PHONE → Value: "+1 555 123 4567"
```

**Child Node (Blog Section):**
```
Key: COMPANY_NAME → Value: "Acme Blog"  (overrides parent)
```

**Content Item (Blog Post):**
```html
<h1>$value(COMPANY_NAME)</h1>  <!-- Displays "Acme Blog" -->
<p>Call: $value(SUPPORT_PHONE)</p>  <!-- Displays "+1 555 123 4567" -->
```

### Best Practices

1. **Use UPPER_SNAKE_CASE** for keys to improve readability: `MAX_RETRY_COUNT`
2. **Group related values** in parent nodes for logical organization
3. **Document your keys** to help team members understand their purpose
4. **Avoid duplication** by leveraging inheritance whenever possible
5. **Use descriptive names** that clearly indicate the value's purpose

---

## Integration with API

Key-value pairs are fully accessible via Nodify's **REST API**:

### Retrieve Values via API

```http
GET /v0/content/code/{content_code}?includeValues=true
```

**Response:**
```json
{
  "content": "<p>Welcome, $value(USERNAME)!</p>",
  "resolvedValues": {
    "USERNAME": "John Doe",
    "USER_PLAN": "Premium"
  }
}
```

### Programmatic Value Resolution

```http
GET /v0/content/code/{content_code}/resolve
```

Returns the content with all `$value()` placeholders automatically replaced.

---

## Comparison with Translations ($trans)

| Feature | `$value(KEY)` | `$trans(KEY)` |
| :--- | :--- | :--- |
| **Purpose** | Dynamic data insertion | Multilingual text |
| **Language support** | Single value | Multiple language codes |
| **Use case** | Configuration, user data | UI labels, messages |
| **Inheritance** | Yes (from parent nodes) | Yes (from parent nodes) |
| **Override priority** | Closest definition wins | Closest definition per language |

```html
<!-- Values (language-independent) -->
<p>Welcome, $value(USER_NAME)</p>

<!-- Translations (language-dependent) -->
<p>$trans(WELCOME_MESSAGE)</p>
```

---

## Benefits of Key-Value Management

| Benefit | Description |
| :--- | :--- |
| **Reusability** | Define once, use everywhere |
| **Consistency** | Same value appears across all content |
| **Maintainability** | Update in one place, propagate everywhere |
| **Flexibility** | Override at any level of the hierarchy |
| **API-friendly** | Access values programmatically |
| **i18n compatible** | Works alongside translation system |
| **No coding required** | Marketing teams can manage values independently |

---

## Conclusion

The key-value pair system in **Nodify Headless CMS** provides an efficient way to manage reusable data across your templating structure. As an **open source** platform with a powerful **API**, **i18n** support, and intuitive inheritance rules, Nodify ensures flexibility, consistency, and easy updates across all your content.

Whether you're managing site configuration, user data, or design tokens, the `$value()` syntax makes dynamic content rendering simple and powerful.



#Nodify #HeadlessCMS #KeyValueStore #DynamicContent #TemplatingSystem #WebDevelopment
#ContentManagement #ReusableData #DataStorage #WebsiteCustomization #CMSIntegration
#OpenSource #Java #API #i18n #ValueManagement #Inheritance #ContentHierarchy
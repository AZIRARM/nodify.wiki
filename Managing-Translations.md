# Managing Translations (i18n) in Nodify Headless CMS Templating System

## Introduction

Handling translations efficiently is crucial for multilingual websites. In **Nodify Headless CMS** (an **open source**, **Java**-based platform), translations are accessible using the `$translate(KEY_TRANSLATION)` syntax, allowing content to be dynamically translated based on the available language settings.

With built-in **i18n** (internationalization) support and a powerful **API**, Nodify makes it easy to manage multilingual content at scale — whether you're targeting 2 languages or 200.

---

## Why Use Nodify for Multilingual Content?

| Feature | Benefit |
| :--- | :--- |
| **Hierarchical inheritance** | Define translations once at parent level, inherit everywhere |
| **Fallback mechanisms** | Automatically use default language when translation is missing |
| **API-first design** | Retrieve translated content programmatically |
| **SEO-friendly URLs** | Language-specific slugs for better international SEO |
| **Open source** | Full control over your translation workflow |

---

## Creating Translations

Translations can be created in two ways:

### 1. From a Content Item
Click on the **"Translations"** option within the content editor to define translations specific to that content.

### 2. From a Node
Click the **"Translation"** button on a specific node to define translations that can be inherited by all child contents.

### Structure of a Translation Entry

| Field | Description | Example |
| :--- | :--- | :--- |
| **Language Code** | ISO language identifier | `en`, `fr`, `es`, `de`, `ja` |
| **Translation Key** | Unique identifier for the text | `WELCOME_MESSAGE`, `BTN_SUBMIT` |
| **Translation Value** | Translated text in the target language | `Welcome!`, `Bienvenue !`, `¡Bienvenido!` |

### Example Creation

```json
{
  "languageCode": "fr",
  "key": "WELCOME_MESSAGE",
  "value": "Bienvenue sur notre site"
}
```

---

## Accessing Translations

A translation is accessible within a content item if:

1. It is defined **directly in that content item** (highest priority)
2. It exists in **one of its parent nodes** (inherited)

### Priority Rules (Inheritance)

```
Content-level translation > Parent node translation > Grandparent node translation > Default language fallback
```

If multiple translations share the same key, the one defined **closest to the content** (lowest in the hierarchy) takes priority.

### Example Usage in Templates

```html
<!-- Basic usage -->
<h1>$translate(WELCOME_MESSAGE)</h1>
<p>$translate(DESCRIPTION)</p>

<!-- With fallback value -->
<button>$translate(BTN_SUBMIT, Submit)</button>

<!-- In attributes -->
<input placeholder="$translate(SEARCH_PLACEHOLDER, Search...)">

<!-- Nested with values -->
<p>$translate(GREETING, Hello) $value(USER_NAME)</p>
```

---

## Managing Languages

Languages are managed in the **Languages** section within the menu.

### Language Configuration

When creating a node or content item, you must:
- **Choose a default language** (required) – used as fallback when translations are missing
- **Select optional secondary languages** (as needed)

### Supported Language Codes

| Language | Code | Example Translation Key |
| :--- | :--- | :--- |
| English | `en` | `Welcome` |
| French | `fr` | `Bienvenue` |
| Spanish | `es` | `Bienvenido` |
| German | `de` | `Willkommen` |
| Italian | `it` | `Benvenuto` |
| Portuguese | `pt` | `Bem-vindo` |
| Japanese | `ja` | `いらっしゃいませ` |
| Chinese | `zh` | `欢迎` |
| Arabic | `ar` | `مرحباً` |
| Russian | `ru` | `Добро пожаловать` |

### Fallback Logic

```
1. Requested language translation exists? → Use it
2. No → Use default language translation
3. No default language translation? → Display the translation key itself
```

---

## Translation Inheritance Example

**Parent Node (Global - English default):**
```
Key: SITE_TITLE → en: "My Awesome Site" | fr: "Mon Super Site"
Key: BTN_CONTACT → en: "Contact Us" | fr: "Contactez-nous"
```

**Child Node (Blog Section - no overrides):**
- Inherits all parent translations automatically

**Content Item (Blog Post - partial override):**
```
Key: SITE_TITLE → en: "Blog Post Title" (overrides only English)
```

**Result:**
- English users see: `Blog Post Title`
- French users see: `Mon Super Site` (inherited from parent)

---

## API Integration for Translations

Nodify's **REST API** provides full access to translated content:

### Retrieve Content with Translations

```http
GET /v0/content/code/{content_code}?lang=fr
```

**Response:**
```json
{
  "content": "<h1>$translate(WELCOME_MESSAGE)</h1>",
  "resolvedContent": "<h1>Bienvenue sur notre site</h1>",
  "language": "fr",
  "availableLanguages": ["en", "fr", "es"]
}
```

### Get All Translations for a Key

```http
GET /v0/translations/key/{translation_key}
```

**Response:**
```json
{
  "key": "WELCOME_MESSAGE",
  "translations": {
    "en": "Welcome",
    "fr": "Bienvenue",
    "es": "Bienvenido"
  }
}
```

### Language-Specific Slug for SEO

```http
GET /v0/content/slug/{slug}?lang=fr
```

Returns the French version of the content with French URL structure.

---

## Comparison: $translate vs $value

| Feature | `$translate(KEY)` | `$value(KEY)` |
| :--- | :--- | :--- |
| **Purpose** | Multilingual text | Dynamic data insertion |
| **Language support** | Multiple language codes | Single value (language-independent) |
| **Use case** | UI labels, messages, headings | Configuration, user data, settings |
| **Inheritance** | Yes (from parent nodes) | Yes (from parent nodes) |
| **Fallback** | Default language | No fallback (or custom default) |

```html
<!-- Translation: changes with language -->
<h1>$translate(WELCOME_MESSAGE)</h1>

<!-- Value: same regardless of language -->
<p>User ID: $value(USER_ID)</p>
```

---

## Best Practices for Translation Management

### 1. Use Consistent Key Naming Conventions

| Convention | Example |
| :--- | :--- |
| **UPPER_SNAKE_CASE** | `WELCOME_MESSAGE`, `BTN_SUBMIT` |
| **Section prefix** | `HEADER_TITLE`, `FOOTER_COPYRIGHT` |
| **Action prefix** | `BTN_SAVE`, `LBL_EMAIL` |

### 2. Group Translations Logically

```
Global translations (parent node)
├── UI labels (BTN_, LBL_)
├── Messages (MSG_, ERROR_)
└── SEO (META_TITLE_, META_DESC_)

Section-specific translations (child node)
└── Blog section (BLOG_TITLE, BLOG_READ_MORE)
```

### 3. Plan Your Language Hierarchy

- Set a **default language** at the root node
- Override only when necessary at lower levels
- Use inheritance to reduce duplication

### 4. Regular Translation Audits

- Check for missing translations
- Update outdated content
- Remove unused translation keys

---

## Use Cases for Multilingual Content

| Use Case | How Nodify Helps |
| :--- | :--- |
| **Global e-commerce** | Product descriptions in 20+ languages |
| **Corporate website** | Consistent brand messaging worldwide |
| **SaaS platform** | UI translations for international users |
| **Blog / News site** | Articles available in multiple languages |
| **Mobile app backend** | API delivers content in user's preferred language |
| **Enterprise portal** | Department-specific translations with inheritance |

---

## SEO Benefits of Proper i18n

| SEO Feature | Implementation in Nodify |
| :--- | :--- |
| **hreflang tags** | Automatically generated from language codes |
| **Language-specific URLs** | `/en/about` and `/fr/a-propos` |
| **Content negotiation** | `Accept-Language` header support |
| **Sitemap generation** | Separate sitemaps per language |
| **Canonical URLs** | Cross-language canonical references |

---

## Conclusion

The translation system in **Nodify Headless CMS** provides flexible, hierarchical management for multilingual websites. As an **open source** platform with a powerful **API**, **i18n** support, and intuitive inheritance rules, Nodify ensures that every piece of content is displayed in the appropriate language while maintaining structured control over translations.

Whether you're managing 2 languages or 200, Nodify's `$translate()` syntax and language management tools make internationalization simple and effective.


#Nodify #HeadlessCMS #i18n #TranslationManagement #MultilingualSupport #Localization #WebsiteTranslation #TemplatingSystem
#ContentManagement #LanguageSupport #DynamicTranslations #WebDevelopment #Internationalization #L10n #Globalization
#OpenSource #Java #API #SEO #Hreflang #MultilingualSEO
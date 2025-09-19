## 📈 Digital Marketing Documentation
<img src="https://github.com/user-attachments/assets/38844c3a-cf22-4109-9fa5-697b0448e952" alt="nodify-marketing-digital-doc" width="600" />

Nodify is a headless CMS designed for marketing teams to efficiently create and distribute content while analyzing its performance.

### 1. Content Creation and Organization

* Go to **Your Projects** → click **"+"** → name your node and select the language.  
<img src="https://github.com/user-attachments/assets/921a3c9f-4268-4fa9-868e-4a7f18412cda" alt="create-node" width="600" />

<img src="https://github.com/user-attachments/assets/8b7329c0-9c5a-451b-8ba2-f1dc7a691af0" alt="node-config" width="600" />

<img src="https://github.com/user-attachments/assets/34201d23-e45e-49ed-99db-2fc7c936eefa" alt="node-hierarchy" width="600" />

* Each node can contain multiple contents (articles, pages, products, etc.) and other nodes (children).  
<img src="https://github.com/user-attachments/assets/f49dbe2d-257a-4ee9-b855-020c07e0a24f" alt="node-content" width="600" />

<img src="https://github.com/user-attachments/assets/a5b4a425-ee1e-4b2a-afde-dc7b24b5f2c1" alt="node-tree" width="600" />

### 2. Advanced Content Management

* **Translations**: managed via key-value pairs and language codes, inherited by sub-nodes.  
<img src="https://github.com/user-attachments/assets/f5fa71b5-faee-4ba7-885c-b9994a6f164d" alt="translations" width="600" />

* **Visibility rules**: enable/disable a node or content based on boolean conditions or dates.  
<img src="https://github.com/user-attachments/assets/d65cdf14-d39d-440e-9c1d-e93f723e84da" alt="visibility-rules" width="600" />

### 3. From Draft to Publication

* **SNAPSHOT**: content under editing, invisible to the public.  
* **PUBLISHED**: content visible to everyone and counted in analytics.  
* **History**: ability to revert to a previous version.  

### 4. Analytics (New)

Nodify provides an **Analytics menu** to track performance **for PUBLISHED content only**:

* **User feedback**: ratings and comments.  
* **Clicks**: number of clicks on content.  
* **Impressions**: number of views.  

> Marketing tip: use this data to adjust campaigns and improve your best-performing content.  

<img width="800" alt="Capture d'écran 2025-09-19 162519" src="https://github.com/user-attachments/assets/7b9e9899-aea9-47aa-90a4-68ee92634cf4" />

### 5. Templates

You can use templates to quickly create consistent pages without coding.

**Template example:**

* `html-1` : Header (logo, menu)  
* `html-2` : Footer  
* `css-1` : Styles  
* `html-3` : Content block (articles, promotions)  
* `JS-1` : Interactions / tracking  

**Assembling the page:**

```html
<html>
<head>
    <style>$content(css-1)</style>
</head>
<body>
    $content(html-1) <!-- Header -->
    $content(html-3) <!-- Marketing content -->
    $content(html-2) <!-- Footer -->
    <script>$content(JS-1)</script>
</body>
</html>
````

> Advantages: fast creation, graphic consistency, easy updates, simplified tracking via Analytics.

---

#Nodify #HeadlessCMS #DigitalMarketing #MarketingTech #ContentMarketing #Analytics #MarketingAutomation #WebContent #MarketingTeam #MarketingTools #Templates #ContentCreation #PerformanceTracking #MarketingStrategy #MarketingAnalytics


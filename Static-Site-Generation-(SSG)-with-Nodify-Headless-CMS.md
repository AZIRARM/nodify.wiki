# Static Site Generation (SSG) with Nodify Headless CMS

> **Tags**: `SSG`, `Static Site Generation`, `Headless CMS`, `Nodify`, `GitHub Pages`, `Jamstack`, `Webhook`, `CI/CD`, `Automation`

## Introduction

Nodify Headless CMS enables you to **automatically generate static websites** directly from your nodes and content. Leveraging its powerful templating, translation, versioning, and webhook capabilities, you can deploy static sites to any platform (GitHub Pages, Netlify, Vercel, or your own server) right from the Nodify interface.

**The advantage?** A single platform to manage all your static sites with Nodify's advanced features: versions, translations, business rules, and collaboration.

---

## Table of Contents

- [1. Enabling SSG on a Node or Content](#1-enabling-ssg-on-a-node-or-content)
- [2. How It Works](#2-how-it-works)
- [3. Environment Variables](#3-environment-variables)
- [4. Step-by-Step Example with GitHub Pages](#4-step-by-step-example-with-github-pages)
  - [4.1 Prerequisites](#41-prerequisites)
  - [4.2 Creating a GitHub Token](#42-creating-a-github-token)
  - [4.3 Configuring the Environment Variable in GitHub](#43-configuring-the-environment-variable-in-github)
  - [4.4 Nodify Configuration](#44-nodify-configuration)
  - [4.5 The Complete GitHub Action](#45-the-complete-github-action)
  - [4.6 GitHub Pages Configuration](#46-github-pages-configuration)
- [5. Generation Flow](#5-generation-flow)
- [6. Key Points Summary](#6-key-points-summary)
- [7. Benefits](#7-benefits)
- [8. Conclusion](#8-conclusion)

---

## 1. Enabling SSG on a Node or Content

For a node or content to be included in static site generation, you must enable the **SSG** option in its edit screen.

### On a Node (project, folder, category...)

- Open the node edit screen
- Enable the **SSG** field
- Configure the following fields:
  - **Trigger URL**: The remote webhook URL (e.g., GitHub API, Netlify)
  - **Trigger Secret**: Authentication secret (e.g., GitHub token)
  - **Folder**: The remote target folder where the site will be generated
  - **Resource Name**: The content name on the remote site

### On Content (HTML page, JSON file, CSS, JS...)

- Open the content edit screen
- Enable the **SSG** field
- Configure the following fields:
  - **Folder**: Target subfolder (relative to the parent folder)
  - **File Name**: Generated file name (e.g., `index.html`, `data.json`)

> ⚠️ **Important**: If `SSG` is not enabled, the node or content will be ignored during generation.

---

## 2. How It Works

Nodify Headless CMS acts as a **static site factory**. You benefit from all its features:

- **Templating**: Use variables and translations
- **Multilingual**: Manage your sites in multiple languages
- **Versioning**: Keep a history of your changes
- **Business Rules**: Automate publishing workflows
- **Collaboration**: Work with multiple users on the same site

When you **publish** a root node, Nodify sends an `ssg-node` event to the configured Trigger URL. The receiver **must listen for this event**.

The receiver (GitHub Action, webhook, etc.) needs to know your Nodify API URL to fetch the content. This URL is stored in an environment variable.

---

## 3. Environment Variables

Before configuring your receiver, you must define the following environment variable:

| Variable | Description | Example |
|----------|-------------|---------|
| `NODIFY_API_URL` | Your Nodify instance URL | `https://nodify-api.example.com` |

### Where to configure this variable?

#### On GitHub (for GitHub Actions)

1. Go to your repository: **Settings** → **Secrets and variables** → **Actions**
2. Click on the **Variables** tab
3. Click **New repository variable**
4. **Name**: `NODIFY_API_URL`
5. **Value**: `https://nodify-api.example.com`
6. Click **Add variable**

> 📝 **Note**: This variable will be accessible in your workflow via `${{ vars.NODIFY_API_URL }}`.

---

## 4. Step-by-Step Example with GitHub Pages

Let's walk through deploying to **GitHub Pages**.

### 4.1 Prerequisites

- A GitHub repository
- A GitHub token with `repo` permissions
- A dedicated branch (e.g., `headless-cms`)
- GitHub Pages enabled on that branch with the `/docs` folder
- The `NODIFY_API_URL` variable configured (see [Section 3](#3-environment-variables))

### 4.2 Creating a GitHub Token

1. Go to **GitHub Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Generate a new token with `repo` permissions
3. Copy the token (you won't be able to see it again)

### 4.3 Configuring the Environment Variable in GitHub

1. Go to your repository: **Settings** → **Secrets and variables** → **Actions**
2. Click the **Variables** tab
3. Click **New repository variable**
4. **Name**: `NODIFY_API_URL`
5. **Value**: `https://nodify-api.example.com`
6. Click **Add variable**

### 4.4 Nodify Configuration

In your root node (or project):

- **SSG**: ✅ Enabled
- **Trigger URL**: `https://api.github.com/repos/{owner}/{repository}/dispatches`
- **Trigger Secret**: Your GitHub token
- **Folder**: `my-site` (or your site name)

### 4.5 The Complete GitHub Action

Create a file `.github/workflows/ssg.yml` in your repository:

```yaml
name: SSG Node Generator
# This workflow is triggered by a repository_dispatch event
on:
  repository_dispatch:
    types: [ssg-node]  # The event type MUST be "ssg-node"

# Required permissions to write to the repository
permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      # 1. Checkout repository code
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0
          ref: headless-cms  # Target branch

      # 2. Install Python
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      # 3. Generate the static site
      - name: Generate static site
        env:
          # Get the environment variable configured in GitHub
          API_URL: ${{ vars.NODIFY_API_URL }}
          # Get the node code from the webhook payload
          NODE_CODE: ${{ github.event.client_payload.code }}
          # Get the root folder from the payload
          ROOT_FOLDER: ${{ github.event.client_payload.folder }}
        run: |
          python3 << 'EOF'
          import json
          import os
          import subprocess
          import base64
          
          # Retrieve environment variables
          API_URL = os.environ.get('API_URL', '')
          NODE_CODE = os.environ.get('NODE_CODE', '')
          ROOT_FOLDER = os.environ.get('ROOT_FOLDER', '')
          
          print("=== SSG NODE GENERATOR ===")
          print(f"API_URL: {API_URL}")
          print(f"NODE_CODE: {NODE_CODE}")
          print(f"ROOT_FOLDER: {ROOT_FOLDER}")
          
          # Verify API URL is present
          if not API_URL:
              print("ERROR: API_URL not set")
              exit(1)
          
          # Verify node code is present
          if not NODE_CODE or NODE_CODE == 'null':
              print("No node code")
              exit(0)
          
          # Destination directory (everything goes into docs/)
          base_dir = os.path.join("docs", ROOT_FOLDER) if ROOT_FOLDER else "docs"
          print(f"Base directory: {base_dir}")
          os.makedirs(base_dir, exist_ok=True)
          
          # Function to make HTTP requests
          def fetch_url(url):
              result = subprocess.run(['curl', '-s', url], capture_output=True, text=True)
              return result.stdout
          
          # Function to save text or JSON content
          def save_content(payload, output_dir, filename):
              filepath = os.path.join(output_dir, filename)
              os.makedirs(os.path.dirname(filepath) if os.path.dirname(filepath) else output_dir, exist_ok=True)
              
              if isinstance(payload, (dict, list)):
                  with open(filepath, 'w', encoding='utf-8') as f:
                      json.dump(payload, f, indent=2, ensure_ascii=False)
              else:
                  with open(filepath, 'w', encoding='utf-8') as f:
                      f.write(str(payload))
              
              print(f"  SAVED: {filepath}")
          
          # Function to save binary files (images, documents)
          def save_file(file_data, output_dir, filename):
              filepath = os.path.join(output_dir, filename)
              os.makedirs(os.path.dirname(filepath) if os.path.dirname(filepath) else output_dir, exist_ok=True)
              
              with open(filepath, 'wb') as f:
                  f.write(file_data)
              print(f"  SAVED FILE: {filepath}")
          
          # Recursive function to process a node and its children
          def process_node(node_code, output_dir):
              print(f"\n=== Processing node: {node_code} ===")
              print(f"Output directory: {output_dir}")
              
              # 1. Fetch all contents of the current node
              url = f"{API_URL}/contents/node/code/{node_code}?fillValues=true&withFiles=true"
              print(f"Fetching contents: {url}")
              
              response = fetch_url(url)
              if not response or response == 'null':
                  print(f"No contents found")
              else:
                  try:
                      contents = json.loads(response)
                      if not isinstance(contents, list):
                          contents = [contents]
                      
                      print(f"Found {len(contents)} content(s)")
                      
                      for item in contents:
                          if not isinstance(item, dict):
                              print(f"  SKIP: not a dict")
                              continue
                          
                          # Check SSG flag
                          ssg = item.get('ssg', True)
                          if ssg is False or ssg == 'false':
                              print(f"  SKIP: {item.get('code', 'unknown')} (ssg=false)")
                              continue
                          
                          content_type = item.get('type', '')
                          code = item.get('code', '')
                          file_name = item.get('fileName')
                          
                          # Handle binary files (images, documents)
                          if content_type in ['FILE', 'PICTURE']:
                              file_obj = item.get('file')
                              if file_obj and 'data' in file_obj:
                                  data_str = file_obj['data']
                                  # Extract base64 (format: "data:image/jpeg;base64,...")
                                  if ',' in data_str:
                                      base64_data = data_str.split(',', 1)[1]
                                  else:
                                      base64_data = data_str
                                  
                                  try:
                                      file_bytes = base64.b64decode(base64_data)
                                      # Determine filename
                                      if file_name:
                                          filename = file_name
                                      elif 'name' in file_obj:
                                          filename = file_obj['name']
                                      else:
                                          ext = 'jpg' if content_type == 'PICTURE' else 'bin'
                                          filename = f"{code}.{ext}"
                                      
                                      save_file(file_bytes, output_dir, filename)
                                  except Exception as e:
                                      print(f"  ERROR decoding file: {e}")
                              continue
                          
                          # Handle normal content (HTML, CSS, JS, JSON)
                          payload = item.get('payload')
                          if not payload:
                              print(f"  SKIP: no payload for {code}")
                              continue
                          
                          # Determine filename
                          if file_name:
                              filename = file_name
                          else:
                              ext = content_type.lower()
                              if ext == 'style':
                                  ext = 'css'
                              elif ext == 'script':
                                  ext = 'js'
                              else:
                                  ext = ext.lower()
                              filename = f"{code}.{ext}"
                          
                          save_content(payload, output_dir, filename)
                          
                  except json.JSONDecodeError as e:
                      print(f"Error parsing contents: {e}")
              
              # 2. Fetch child nodes (recursive)
              url = f"{API_URL}/nodes/parent/{node_code}"
              print(f"Fetching child nodes: {url}")
              
              response = fetch_url(url)
              if not response or response == 'null' or response == '[]':
                  print(f"No child nodes found")
                  return
              
              try:
                  nodes = json.loads(response)
                  if not isinstance(nodes, list):
                      nodes = [nodes]
                  
                  print(f"Found {len(nodes)} child node(s)")
                  
                  for node in nodes:
                      child_code = node.get('code')
                      child_folder = node.get('folder')
                      node_name = node.get('name', child_code)
                      node_ssg = node.get('ssg', True)
                      
                      if not child_code:
                          continue
                      
                      # Check SSG flag on child node
                      if node_ssg is False or node_ssg == 'false':
                          print(f"  SKIP node: {node_name} ({child_code}) (ssg=false)")
                          continue
                      
                      # Create folder for child node
                      target_dir = os.path.join(output_dir, child_folder if child_folder else node_name)
                      print(f"  Child node: {node_name} ({child_code}) -> folder: {target_dir}")
                      
                      # Recursive call
                      process_node(child_code, target_dir)
                      
              except json.JSONDecodeError as e:
                  print(f"Error parsing nodes: {e}")
          
          # Start processing from the root node
          process_node(NODE_CODE, base_dir)
          
          print("\n=== SSG GENERATION COMPLETED ===")
          EOF

      # 4. List generated files (debug)
      - name: List generated files
        run: |
          echo "=== Generated files ==="
          find docs -type f 2>/dev/null | head -50
          echo "Total: $(find docs -type f 2>/dev/null | wc -l) files"

      # 5. Commit and push changes to GitHub
      - name: Commit and push
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git checkout headless-cms
          git add docs/
          # Only commit if there are changes
          git diff --staged --quiet || git commit -m "SSG: update from node $NODE_CODE"
          git push origin headless-cms
          echo "Push completed"
```

### 4.6 GitHub Pages Configuration

In your repository:

1. **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `headless-cms`
4. **Folder**: `/docs`

---

## 5. Generation Flow

Here's what happens when you publish a root node:

1. **You publish** a root node (with SSG enabled)
2. **Nodify** automatically sends a POST request to your Trigger URL with:
   ```json
   {
     "event_type": "ssg-node",
     "client_payload": {
       "code": "BLOG-xxx",
       "folder": "my-site",
       "timestamp": "..."
     }
   }
   ```
3. **The GitHub Action** triggers:
   - Reads the `NODIFY_API_URL` environment variable
   - Calls the Nodify API to fetch all content from the node
   - Recursively traverses child nodes
   - For each content with `ssg=true`, saves the file
   - For images/files, decodes base64 and saves binary data
   - Commits and pushes to the `headless-cms` branch in the `docs/` folder
4. **GitHub Pages** automatically deploys the generated site

---

## 6. Key Points Summary

| Element | Description |
|---------|-------------|
| **Event Type** | `ssg-node` (required on the receiver) |
| **SSG Enabled** | Required for a node/content to be included |
| **Trigger URL** | Where to send the publication notification |
| **Trigger Secret** | Authentication (GitHub token) |
| **NODIFY_API_URL** | Environment variable containing your Nodify API URL |
| **Folder** | Remote target folder (e.g., `my-site`, `docs`) |
| **File Name** | Generated file name (e.g., `index.html`) |
| **Target Branch** | `headless-cms` |
| **Output Folder** | `docs/` |

---

## 7. Benefits

- ✅ **Centralization**: All your static sites managed from Nodify
- ✅ **Flexibility**: Template, translate, and version your content
- ✅ **Automation**: Publish = automatic generation
- ✅ **Portability**: Deploy to GitHub Pages, Netlify, Vercel, or your own server
- ✅ **Collaboration**: Work with multiple users on the same platform
- ✅ **Security**: Authentication via token and environment variables

---

## 8. Conclusion

With Nodify Headless CMS, you don't just manage content — you **orchestrate your entire static site infrastructure** from a single interface. Templating, translations, versioning, business rules, and collaboration all come together for a smooth, professional publishing experience.

**Ready to deploy your first static site with Nodify?** Enable SSG on your root node, configure your Trigger URL and the `NODIFY_API_URL` environment variable, and let Nodify do the rest!

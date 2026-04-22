# Deploy Nodify Headless CMS on Synology NAS

In this guide, we will walk you through the **deployment of Nodify Headless CMS** (an **open source**, **Java**-based platform with native **i18n** support and a powerful **API**) on a **Synology NAS** using **Docker and Docker Compose**.

---

## 🚀 Prerequisites

Before you begin, ensure you have the following:

| Prerequisite | Description |
| :--- | :--- |
| **Synology NAS** | Any model supporting Docker (DSM 6.0 or later) |
| **Docker installed** | Available via Synology Package Center |
| **Docker Compose** | Built into Synology's Docker UI |
| **SSH access** | Optional — for command-line deployment |
| **File Station access** | For creating directories |

---

## 📁 Step 1: Create a Directory for Nodify

Before deploying Nodify, create a dedicated folder to store the configuration files:

1. Open **File Station** on your Synology NAS
2. Navigate to a location where you want to store Nodify (e.g., `/docker`)
3. **Create a new folder** named `nodify`

```
/docker/
└── nodify/
    └── docker-compose.yml
```

---

## 📝 Step 2: Add the `docker-compose.yml` File

Inside the newly created `nodify` folder:

1. Open **SSH** (if enabled) or access the folder via **File Station**
2. **Create a new file** named `docker-compose.yml`
3. Copy and paste the following content into the file:

```yaml
version: '3.8'

services:
  mongo:
    image: "l33tlamer/mongodb-without-avx"
    volumes:
      - mongo:/data/db
      - mongo-conf:/data/configdb

  nodify-core:
    image: azirar/nodify-core:latest
    depends_on:
      - mongo
    environment:
      MONGO_URL: "mongodb://mongo:27017/nodify"
      ADMIN_PWD: Admin13579++
    expose:
      - "8080"

  nodify-api:
    image: azirar/nodify-api:latest
    depends_on:
      - mongo
    environment:
      MONGO_URL: "mongodb://mongo:27017/nodify"
    expose:
      - "9080"

  nodify-studio:
    image: azirar/nodify-studio:latest
    depends_on:
      - nodify-core
      - nodify-api
    ports:
      - 80:80
    environment:
      EXPERT_CONTENT_CORE_URL: "http://nodify-core:8080"
      EXPERT_CONTENT_API_URL: "http://nodify-api:9080"

volumes:
  mongo:
  mongo-conf:
```

### Service Overview

| Service | Image | Port | Description |
| :--- | :--- | :--- | :--- |
| **mongo** | `l33tlamer/mongodb-without-avx` | Internal | Database for content storage (AVX-compatible for older Synology CPUs) |
| **nodify-core** | `azirar/nodify-core:latest` | 8080 (internal) | Core content management engine (handles authentication) |
| **nodify-api** | `azirar/nodify-api:latest` | 9080 (internal) | REST API for content delivery |
| **nodify-studio** | `azirar/nodify-studio:latest` | 80 (exposed) | Web-based administration interface |

---

## 🛠️ Step 3: Deploy Nodify Using Docker

Now, let's start the containers via the **Synology DSM Docker UI**:

### Method A: Using Docker UI (Recommended)

1. Open **Docker** from the Synology DSM main menu
2. Go to the **Container** tab and click **Add**
3. Select **Create with Docker Compose**
4. Choose the `nodify` folder containing the `docker-compose.yml` file
5. Give your project a name (e.g., `nodify-cms`)
6. Click **Next**, then **Apply**
7. Wait for the deployment to complete (may take a few minutes)

### Method B: Using SSH (Alternative)

If you prefer the command line:

```bash
ssh admin@your-nas-ip
cd /docker/nodify
docker-compose up -d
```

---

## 🌐 Step 4: Access Nodify Headless CMS

Once the containers are running:

1. Open a web browser
2. Go to:
```
http://YOUR_NAS_IP
```
(Replace `YOUR_NAS_IP` with your Synology NAS IP address)

3. Log in using the default credentials:

| Field | Value |
| :--- | :--- |
| **Username / Email** | `admin@nodify.app` |
| **Password** | `Admin13579++` |

> ⚠️ **Security Tip:** Change your default password after your first login.

---

## 🔐 Step 5: Configure Synology SSO Authentication (Optional)

If you have activated the **Synology SSO Server** package on your NAS, you can configure Nodify to use it for authentication. This allows you to log in to Nodify using your Synology NAS user accounts.

**Important:** The authentication configuration must be added to the `nodify-core` service (not `nodify-studio`), as `nodify-core` handles all authentication logic.

### Prerequisites for SSO Integration

| Requirement | Description |
| :--- | :--- |
| **Synology SSO Server** | Installed and configured via Package Center |
| **OAuth2 / OpenID Connect** | Enabled in Synology SSO Server |
| **Application registered** | Nodify registered as an OAuth2/OIDC client |

### Configuration Steps

#### 1. Enable Synology SSO Server

- Install **SSO Server** from the Synology Package Center
- Configure it to act as an **OAuth2 / OpenID Connect provider**
- Note your NAS SSO endpoints:
  - Authorization URI: `https://your-nas-ip:port/oauth/authorize`
  - Token URI: `https://your-nas-ip:port/oauth/token`
  - User Info URI: `https://your-nas-ip:port/oauth/userinfo`

#### 2. Register Nodify as a Client Application

In Synology SSO Server, register Nodify with:
- **Client ID**: `nodify`
- **Client Secret**: (generate a secure secret)
- **Redirect URI**: `http://your-nas-ip/callback`

#### 3. Configure Nodify Core with OAuth2 Environment Variables

Add the following environment variables to your `docker-compose.yml` under the `nodify-core` service:

```yaml
nodify-core:
  image: azirar/nodify-core:latest
  depends_on:
    - mongo
  environment:
    MONGO_URL: "mongodb://mongo:27017/nodify"
    ADMIN_PWD: Admin13579++
    # Synology SSO OAuth2 Configuration
    AUTH_MODE: oauth2
    OAUTH2_ENABLED: "true"
    OAUTH2_AUTHORIZATION_URI: "https://your-nas-ip/oauth/authorize"
    OAUTH2_TOKEN_URI: "https://your-nas-ip/oauth/token"
    OAUTH2_USER_INFO_URI: "https://your-nas-ip/oauth/userinfo"
    OAUTH2_CLIENT_ID: "nodify"
    OAUTH2_CLIENT_SECRET: "your_generated_secret"
    OAUTH2_SCOPE: "openid profile email"
    OAUTH2_ROLES_CLAIM: "roles"
    OAUTH2_USER_NAME_CLAIM: "preferred_username"
  expose:
    - "8080"
```

#### 4. Re-deploy Nodify

After updating the configuration:

```bash
cd /docker/nodify
docker-compose down
docker-compose up -d
```

#### 5. Test SSO Authentication

- Access `http://YOUR_NAS_IP`
- You should be redirected to the Synology SSO login page
- Log in with your Synology NAS user credentials
- You will be redirected back to Nodify, authenticated

### Alternative: OpenID Connect Mode

If your Synology SSO Server supports OpenID Connect, add this configuration to `nodify-core` instead:

```yaml
nodify-core:
  environment:
    MONGO_URL: "mongodb://mongo:27017/nodify"
    ADMIN_PWD: Admin13579++
    AUTH_MODE: openid
    OPENID_ENABLED: "true"
    OPENID_ISSUER_URI: "https://your-nas-ip"
    OPENID_CLIENT_ID: "nodify"
    OPENID_CLIENT_SECRET: "your_generated_secret"
    OPENID_JWK_SET_URI: "https://your-nas-ip/jwks"
    OPENID_USER_INFO_URI: "https://your-nas-ip/oauth/userinfo"
    OPENID_AUTHORIZATION_URI: "https://your-nas-ip/oauth/authorize"
    OPENID_TOKEN_URI: "https://your-nas-ip/oauth/token"
    OPENID_LOGOUT_URI: "https://your-nas-ip/oauth/logout"
    OPENID_ROLES_CLAIM: "realm_access.roles"
    OPENID_USER_NAME_CLAIM: "preferred_username"
```

### Complete docker-compose.yml with OAuth2 on nodify-core

```yaml
version: '3.8'

services:
  mongo:
    image: "l33tlamer/mongodb-without-avx"
    volumes:
      - mongo:/data/db
      - mongo-conf:/data/configdb

  nodify-core:
    image: azirar/nodify-core:latest
    depends_on:
      - mongo
    environment:
      MONGO_URL: "mongodb://mongo:27017/nodify"
      ADMIN_PWD: Admin13579++
      AUTH_MODE: oauth2
      OAUTH2_ENABLED: "true"
      OAUTH2_AUTHORIZATION_URI: "https://your-nas-ip/oauth/authorize"
      OAUTH2_TOKEN_URI: "https://your-nas-ip/oauth/token"
      OAUTH2_USER_INFO_URI: "https://your-nas-ip/oauth/userinfo"
      OAUTH2_CLIENT_ID: "nodify"
      OAUTH2_CLIENT_SECRET: "your_generated_secret"
      OAUTH2_SCOPE: "openid profile email"
      OAUTH2_ROLES_CLAIM: "roles"
      OAUTH2_USER_NAME_CLAIM: "preferred_username"
    expose:
      - "8080"

  nodify-api:
    image: azirar/nodify-api:latest
    depends_on:
      - mongo
    environment:
      MONGO_URL: "mongodb://mongo:27017/nodify"
    expose:
      - "9080"

  nodify-studio:
    image: azirar/nodify-studio:latest
    depends_on:
      - nodify-core
      - nodify-api
    ports:
      - 80:80
    environment:
      EXPERT_CONTENT_CORE_URL: "http://nodify-core:8080"
      EXPERT_CONTENT_API_URL: "http://nodify-api:9080"

volumes:
  mongo:
  mongo-conf:
```

### Benefits of Using Synology SSO

| Benefit | Description |
| :--- | :--- |
| **Centralized user management** | Use existing Synology NAS users |
| **Single Sign-On (SSO)** | Log in once across multiple applications |
| **Enhanced security** | Leverage Synology's security features |
| **No additional user database** | Eliminates need for separate Nodify users |
| **Audit logging** | Track authentication events via Synology logs |

---

## ✅ Post-Deployment Checklist

After successful deployment, verify the following:

| Check | Status |
| :--- | :--- |
| ✅ All 4 containers are running (Docker UI) | ☐ |
| ✅ Can access the Nodify Studio at `http://YOUR_NAS_IP` | ☐ |
| ✅ Can log in with `admin@nodify.app` / `Admin13579++` | ☐ |
| ✅ (Optional) Can log in with Synology SSO credentials | ☐ |
| ✅ Can create a new node | ☐ |
| ✅ Can add content | ☐ |

---

## 🔧 Troubleshooting

### Containers not starting?

| Issue | Solution |
| :--- | :--- |
| **Port 80 already in use** | Change the port mapping in `docker-compose.yml` from `80:80` to `8080:80` (or any available port) |
| **MongoDB AVX error** | The image `l33tlamer/mongodb-without-avx` is specifically for older Synology CPUs without AVX support |
| **Permission denied** | Ensure the `nodify` folder has proper read/write permissions |
| **Cannot access Studio** | Check firewall settings on your Synology NAS |

### SSO Authentication Issues

| Issue | Solution |
| :--- | :--- |
| **Redirect URI mismatch** | Ensure the redirect URI in Synology SSO matches Nodify's callback URL |
| **Invalid client credentials** | Verify `OAUTH2_CLIENT_ID` and `OAUTH2_CLIENT_SECRET` in nodify-core configuration |
| **Certificate errors** | Use HTTP for local testing, or configure proper SSL certificates |
| **User not authorized** | Check `OAUTH2_ROLES_CLAIM` mapping for proper role assignment |

### Viewing Logs

Via Docker UI:
1. Open **Docker** → **Container**
2. Select a container
3. Click **Details** → **Logs**

Via SSH:
```bash
docker logs nodify-core
docker logs nodify-api
docker logs nodify-studio
```

---

## 📊 Resource Usage

| Component | CPU | Memory (approx) | Storage |
| :--- | :--- | :--- | :--- |
| MongoDB | Low | 256-512 MB | Varies with content |
| nodify-core | Low | 256-512 MB | - |
| nodify-api | Low | 128-256 MB | - |
| nodify-studio | Very low | 64-128 MB | - |
| **Total** | **Low** | **~1 GB** | **~1 GB+** |

---

## 🔄 Updating Nodify

To update to the latest version:

1. **Backup your data** (MongoDB volumes)
2. Pull the latest images:
   ```bash
   cd /docker/nodify
   docker-compose pull
   ```
3. Recreate containers:
   ```bash
   docker-compose up -d --force-recreate
   ```

---

## 🗄️ Backup and Restore

### Backup MongoDB Data

The MongoDB data is stored in Docker volumes:
- `mongo` – Main database
- `mongo-conf` – Configuration

To back up:
```bash
docker run --rm -v mongo:/data -v $(pwd):/backup alpine tar czf /backup/mongo-backup.tar.gz /data
```

### Restore from Backup
```bash
docker run --rm -v mongo:/data -v $(pwd):/backup alpine tar xzf /backup/mongo-backup.tar.gz -C /
```

---

## 🎯 Why Deploy Nodify on Synology NAS?

| Benefit | Description |
| :--- | :--- |
| **Self-hosted** | Full control over your content and data |
| **Cost-effective** | No monthly SaaS fees — use your existing NAS |
| **Open source** | No vendor lock-in |
| **Low maintenance** | Synology NAS provides reliable hardware and OS |
| **Local access** | Fast intranet access for internal teams |
| **Secure** | Keep sensitive content behind your firewall |
| **SSO integration** | Leverage Synology SSO Server for centralized authentication (configured on nodify-core) |

---

## 📚 Next Steps

Once Nodify is deployed, you can:

1. **Create your first node** – Organize your content structure
2. **Add content** – Create articles, pages, images, or JSON data
3. **Configure multilingual support** – Set up i18n for global audiences
4. **Use the API** – Integrate with your frontend applications
5. **Install official clients** – Use PHP, Python, Node.js, or Java SDKs
6. **Enable SSO** – Integrate with Synology SSO Server via nodify-core configuration

---

## Conclusion

You have successfully deployed **Nodify Headless CMS** on your **Synology NAS** using **Docker and Docker Compose**. As an **open source**, **Java**-based platform with native **i18n** and a powerful **API**, Nodify is now ready to power your content management needs — all from your own NAS.

Additionally, if you activate the **Synology SSO Server** package, you can configure `nodify-core` to authenticate users via OAuth2 or OpenID Connect, providing centralized authentication and Single Sign-On across your Synology ecosystem.



#Nodify #HeadlessCMS #Synology #SynologyNAS #Docker #DockerCompose #SelfHosted #OpenSource #Java #API #i18n #Multilingual #CMSDeployment #NAS #DSM #MongoDB #WebDevelopment #ContentManagement #SynologySSO #SSO #OAuth2 #OpenIDConnect #Authentication
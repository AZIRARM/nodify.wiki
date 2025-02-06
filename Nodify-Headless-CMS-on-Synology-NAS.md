
# Deploy Nodify Headless CMS on Synology NAS  

In this guide, we will walk you through the **deployment of Nodify Headless CMS** on a **Synology NAS** using **Docker and Docker Compose**.  

## 🚀 Prerequisites  

- A Synology NAS with **Docker installed**  
- Basic knowledge of **Docker Compose**  
- Access to **Synology DSM**  

---

## 📁 Step 1: Create a Directory for Nodify  

Before deploying Nodify, we need to create a dedicated folder:  

1. **Open File Station** on your Synology NAS.  
2. Navigate to a location where you want to store Nodify (e.g., `/docker`).  
3. **Create a new folder** named `nodify`.  

---

## 📝 Step 2: Add the `docker-compose.yml` File  

Inside the newly created `nodify` folder:  

1. Open **SSH** (if enabled) or access the folder via **File Station**.  
2. **Create a new file** named `docker-compose.yml`.  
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

  nodify-ui:
    image: azirar/nodify-ui:latest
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
## 🛠️ Step 3: Deploy Nodify Using Docker

Now, let's start the containers via the Synology DSM Docker UI:
1. Open Docker in DSM.
2. Go to the Container tab and click Add.
3. Select Create with Docker Compose.
4. Choose the nodify folder containing the docker-compose.yml file.
5. Give your project a name (e.g., nodify-cms).
6. Click Next, then Apply, and wait for the deployment to complete

## 🌐 Step 4: Access Nodify Headless CMS
**Open a web browser and go to:**
```cpp
http://YOUR_NAS_IP
```
**Log in using**
* Username: admin
* Password: Admin13579++

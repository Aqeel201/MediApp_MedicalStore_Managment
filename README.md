> **📦 This project now lives in one repository: [Aqeel201/MediApp-Full-Stack](https://github.com/Aqeel201/MediApp-Full-Stack)** (backend + admin panel, mobile app and website, with the Android APK and demo videos). This repo is kept for history.

# MediApp Medical Store Management (older copy)

> **This is an older copy of the MediApp backend.** The maintained version is in **[Aqeel201/MediApp](https://github.com/Aqeel201/MediApp)** (`backend-admin/`), together with the mobile app and the website.

Node.js / Express / MongoDB backend and EJS admin panel for MediApp, an online pharmacy app.

## Run locally

```bash
npm install
cp .env.example .env   # set MONGODB_URI, SECRET_KEY, ADMIN_PASSWORD
npm start
```

Secrets are read from environment variables only; `.env`, uploads, logs and backups are ignored by Git.

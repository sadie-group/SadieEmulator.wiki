# Sadie Setup Guide

One of the easiest (and quickest) ways to get up and running with **Sadie** is by using our [compose repository](https://github.com/project-sadie/compose).

This includes everything you need for a fully-fledged hotel environment.

---

## 🧩 Services Included

- **API backend**
- **WWW / CMS (frontend)**
- **Emulator (server)**
- **Client (Nitro)**
- **Database (MySQL)**

---

## ⚙️ Step 1: Prepare Your Environment

### On Linux
```bash
git clone https://github.com/project-sadie/compose
cd compose
sudo chmod +x ./cloneRepos
./cloneRepos
```

### On Windows  
Use Git Bash to run:
```bash
git clone https://github.com/project-sadie/compose
cd compose
./cloneRepos
```

---

## 🛠️ Step 2: Configuration

Before starting Docker, make sure your configuration files are correctly set up.

### Check the following files:
- `SadieEmulator/appsettings.json`
- `www/.env`
- `api/.env`

### In `nitro-react`, check:
- `public/render-config.json`
- `public/ui-config.json`

> ⚠️ **Note:** Some of these files may have a `.example` suffix — make sure to rename them accordingly (e.g., `appsettings.json.example` ➝ `appsettings.json`).

---

## 🚀 Step 3: Start Docker

To start all services, run:

```bash
docker-compose up
```

You should now have a fully working hotel running locally.
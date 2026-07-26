# Deploy This Static Site to Render — Under 5 Minutes

This is a plain static HTML/CSS/JS site. No build step, no Node.js, no npm — it's served directly by nginx inside a small Docker image.

## Prerequisites

- A [Render](https://render.com) account (free to sign up)
- This code pushed to a GitHub (or GitLab) repository
- Docker installed locally (only needed if you want to test before deploying)

## Option A: Deploy via Render Blueprint (fastest)

1. Push this repo (including `render.yaml` and `Dockerfile`) to GitHub.
2. Go to the [Render Dashboard](https://dashboard.render.com) → **New** → **Blueprint**.
3. Connect your repository. Render will detect `render.yaml` and configure everything automatically (Docker runtime, health check path `/healthz`, etc.).
4. Click **Apply** — Render builds the Docker image and deploys it. Done.

## Option B: Manual Web Service Setup

1. Go to [Render Dashboard](https://dashboard.render.com) → **New** → **Web Service**.
2. Connect your GitHub repo.
3. Set:
   - **Runtime**: Docker
   - **Dockerfile Path**: `./Dockerfile`
   - **Health Check Path**: `/healthz`
4. Click **Create Web Service**. Render builds and deploys automatically on every push to `main`.

## Enable Auto-Deploy from GitHub Actions (optional but included)

1. In Render, open your service → **Settings** → copy the **Deploy Hook URL**.
2. In your GitHub repo, go to **Settings → Secrets and variables → Actions**.
3. Add a new secret named `RENDER_DEPLOY_HOOK_URL` with that URL.
4. Every push to `main` will now run tests, then trigger a Render deploy automatically via `.github/workflows/deploy.yml`.

## Test Locally Before Deploying (optional)

Run these 3 commands from the project root:

```bash
docker build -t static-site:local .
docker run -d --name static-site -p 8080:8080 static-site:local
curl http://localhost:8080/healthz
```

Open `http://localhost:8080` in your browser to view the site. Stop it with:

```bash
docker rm -f static-site
```

## Deploy Right Now (3 commands)

```bash
git add .
git commit -m "Add Render deployment config"
git push origin main
```

Once pushed, Render (Blueprint or manual service) picks it up and deploys automatically. Your site will be live at the `.onrender.com` URL shown in your Render dashboard.
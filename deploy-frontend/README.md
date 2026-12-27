# BenefitFinder India — Frontend Deployment Bundle

This folder (`deploy-frontend/`) contains the production static build (`dist/`) and hosting configs for deploying the BenefitFinder India frontend.

## Included Files
- `dist/` — Built React + Vite static assets (`index.html`, `assets/*`).
- `vercel.json` — SPA fallback rewrites for Vercel.
- `_redirects` — SPA fallback rules for Netlify & Cloudflare Pages.
- `nginx.conf` & `Dockerfile` — Production Nginx container setup.
- `.env.production.example` — Production API URL template (`VITE_API_BASE_URL`).

## Deploy Options

### 1. Vercel / Netlify / Cloudflare Pages (Static)
- Upload `deploy-frontend/dist/` (or connect `frontend/` with build command `npm run build` and output directory `dist`).
- If deploying `frontend/` directly with a separate backend URL, set `VITE_API_BASE_URL=https://your-backend-domain.com` in your host's environment variables and rebuild.

### 2. Docker + Nginx
```bash
cd deploy-frontend
docker build -t benefitfinder-frontend .
docker run -p 8080:80 benefitfinder-frontend
```

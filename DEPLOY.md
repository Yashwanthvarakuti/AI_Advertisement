# Deploying the AI Ad Platform (quick guide)

## Frontend — Vercel (fast)
1. Push repo to GitHub.
2. Create a Vercel project, connect to GitHub and point to the repo. Set the root to the `frontend/` folder or set the framework to Vite and build command `npm run build`.
3. Add environment variables in Vercel if needed (e.g., API base URL if backend is deployed separately).

Optional: automate via GitHub Actions using VERCEL_TOKEN and the Vercel GitHub Action (see `.github/workflows/deploy-frontend.yml`).

## Backend — Render / Fly / OCI Web Service
1. Connect repository to Render or Fly and create a new Web Service.
2. Set build command to `npm ci` and start command to `npm start` (server runs in `backend/`).
3. Add `OPENAI_API_KEY` in the service environment settings.
4. Deploy; you will get a public URL which the frontend can call.

Optional: If you prefer Docker, build and push a Docker image (CI can push to Docker Hub or GHCR), then deploy the image in Render, OCI, etc.

## Notes about secrets
- `OPENAI_API_KEY` is required for the backend to call the OpenAI APIs.
- For automated Vercel deploys: set `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` as GitHub secrets.
- For Docker-based backend deploys: set `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` in GitHub secrets.

If you want, I can add the actual GitHub Actions files to perform these deploy steps; after you push the repo and add the required secrets, the workflows will run and publish a live link.

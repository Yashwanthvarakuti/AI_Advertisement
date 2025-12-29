# AI Ad Platform — Foundation

This workspace contains a minimal foundation for an AI advertising platform (MVP):
- Frontend (simple React/Vite app) — quick chat UI
- Backend (Node.js + Express) — text/image/video generation routes

Important: The video-generation pipeline uses ffmpeg and OpenAI image & TTS APIs. To generate 30s videos, install `ffmpeg` on your machine and provide a valid `OPENAI_API_KEY` in `backend/.env`.

Quick start (backend):

1. cd backend
2. cp .env.example .env && edit .env with your `OPENAI_API_KEY`
3. npm install
4. npm run dev

Note: In this environment I couldn't run `npm` or `git` to start servers or push the repo — you need Node (v18+), npm, and ffmpeg locally to test video generation. The backend also uses `sharp` for composing ad images (some platforms require additional libvips dependencies).

Use the `./scripts/bootstrap.sh` script or `PUSH_GUIDE.md` to initialize git and push to GitHub.

Endpoints:
- POST /api/generate/text — { product, audience, platform }
- POST /api/generate/image — { prompt }
- POST /api/generate/adimage — { adCopy, imageUrl, brand }
- POST /api/generate/video — { product, audience, platform, length }

The `adimage` endpoint composes a polished 1080x1080 ad PNG with text overlay and optional brand logo.

Video output will be stored under `backend/outputs/video-<timestamp>/final.mp4` and served at `/outputs/...` when backend is running.

Next steps I can run for you:
- Scaffold the frontend dev app (Vite + React + Tailwind) and wire up chat UI to backend (done)
- Deploy backend to an instance (e.g., Render, OCI) and frontend to Vercel to get a live link (instructions below)
- Add auth and persistent DB


---

## Deploy a live app (quick path)

1. Create a GitHub repository and push this project (root `ai-ad-platform`).
2. Deploy frontend to Vercel:
   - Connect your GitHub repo to Vercel and point it at the `frontend/` folder or set the build command to `npm run build` and set the output directory to `dist`.
   - Provide a `VERCEL_TOKEN` if you want to automate via Actions.
3. Deploy backend to Render (fast):
   - Create a new web service on Render and connect your GitHub repo.
   - Set the build command to `npm ci` and start command to `npm start` under the `backend/` folder; set environment variable `OPENAI_API_KEY` in the Render dashboard.
4. Configure CORS / allowed origins and update the frontend to call the production backend URL.

---

## Tips to get great, "perfect" ad outputs

- Provide a short, specific product description and a clear audience (e.g., "Fitness app for college students who want quick at-home workouts").
- Include tone and CTA in your prompt (e.g., "Tone: energetic, CTA: Try Free 7-Day Trial").
- For images: mention style (photorealistic / flat / vector), colors, and mood (vibrant, minimal, premium).
- Use the Brand Kit (logo + primary color) for consistent final assets; upload your logo to the Brand section.
- For videos: short scripts work best; the platform automatically splits into scenes, but you can iterate by editing the generated script in the chat.

These tips help the AI produce clean, high-converting creative that looks polished and professional.
If you'd like, I can add GitHub Actions workflows to automatically deploy to Vercel + Render; after you push this repo and add the required secrets (VERCEL_TOKEN, OPENAI_API_KEY, RENDER_API_KEY) the pipeline will auto-deploy and provide the live links.

Tell me if you'd like me to add the deployment workflows and Docker/OCI instructions; I can add them now and open a PR for you.
# Push & Deploy Guide

These steps get the project published and deploy the frontend to Vercel and the backend to Render/Docker Hub.

1. Install prerequisites on your machine:
   - git, gh CLI (optional but recommended), Node.js v18+, ffmpeg (required for video generation)
2. Initialize and push the repo (run in project root):
   - sh ./scripts/bootstrap.sh
   - or manually:
     - git init
     - git checkout -b main
     - git add . && git commit -m "Initial scaffold"
     - Create a GitHub repo and set it as `origin`
     - git push -u origin main
3. Add GitHub Actions secrets (repo → Settings → Secrets → Actions):
   - OPENAI_API_KEY = your OpenAI API key
   - VERCEL_TOKEN, VERCEL_ORG_ID, VERCEL_PROJECT_ID (for Vercel deployment)
   - DOCKERHUB_USERNAME, DOCKERHUB_TOKEN (if using Docker Hub)
   - RENDER_API_KEY (if deploying to Render)
4. After pushing, CI will run and (if secrets are set) deploy the frontend and backend.
5. Once deployed, open the project deployed URLs in Vercel/Render and update `frontend` to use the production backend URL.

If you want me to continue: I can add a workflow that will automatically comment live deployment links on the PR after successful deploy (requires Vercel token). Reply "continue" and I’ll add that workflow and a convenient GH Action that fetches the Vercel deployment URL and posts it as a comment on the commit/PR.
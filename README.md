# New Project

Production-ready scaffold for deploying this app from GitHub.

## What was prepared

- Git repository initialized with `main` as default branch.
- Security-focused `.gitignore` added for Node/web projects.
- Baseline documentation added to guide production deployment.

## Repository bootstrap checklist

1. Create a GitHub repository (empty, no README/license/gitignore).
2. Add remote:
   ```bash
   git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
   ```
3. Push main:
   ```bash
   git push -u origin main
   ```

## Deployment verification

After connecting CI/CD (GitHub Actions / Vercel / Netlify / Render):

- Ensure the default branch is `main`.
- Confirm all required secrets are added in repository settings.
- Trigger a deploy from latest commit.
- Verify health endpoint and app URL return HTTP 200.

## Local run

If this is a Node app:

```bash
npm install
npm run dev
```

Expected dev URL: <http://localhost:3000/>

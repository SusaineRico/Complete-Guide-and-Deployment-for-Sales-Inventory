# Deployment Guide — Sales & Inventory Management System

How the backend and frontend were deployed live, step by step, including the code changes and the issue hit along the way.

**Live links:**
- Frontend: https://sales-inventory-frontend-sigma.vercel.app
- Backend API: https://sales-inventory-backend-eygx.onrender.com

---

## Part 1: Deploying the Backend to Render

### Why Render
Free tier, works well for Node/Express APIs, deploys directly from a GitHub repo.

### Steps

**1. Sign up**
Went to render.com and signed up using GitHub login (lets Render access repos directly, no separate credentials needed).

**2. Create a new Web Service**
- Dashboard → **New +** → **Web Service**
- Connected the `sales-inventory-backend` GitHub repo
- Render auto-detected it as a Node app

**3. Configured the service**
| Setting | Value |
|---|---|
| Name | sales-inventory-backend |
| Region | Singapore |
| Branch | main |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Instance Type | Free |

**4. Added environment variables**
Render can't see the local `.env` file (it's correctly excluded via `.gitignore`), so these had to be added manually in Render's dashboard under **Environment Variables**:

| Key | Value |
|---|---|
| `MONGO_URI` | full MongoDB Atlas connection string |
| `JWT_SECRET` | same secret used locally |
| `PORT` | `5000` |

**5. Deployed**
Clicked **Create Web Service**. Render pulled the repo, ran `npm install`, then `npm start`. Watched the live logs:
```
==> Build successful 🎉
==> Deploying...
==> Running 'node server.js'
Server running on port 5000
MongoDB connected: ac-xxxxxxx-shard-00-00.xxxxx.mongodb.net
==> Your service is live 🎉
==> Available at your primary URL https://sales-inventory-backend-eygx.onrender.com
```

**6. Verified it worked**
Visited the live URL directly in a browser:
```
https://sales-inventory-backend-eygx.onrender.com
```
Got back the expected response:
```json
{"message": "Sales & Inventory API is running"}
```

Confirmed the Atlas connection worked from Render's servers immediately — no repeat of the local DNS/auth issues, since those were specific to the local Windows environment, not the code itself.

**Note on free tier behavior:** Render's free instances spin down after 15 minutes of inactivity. The first request after idle time takes 30–60 seconds to respond while it "wakes up." This is expected, not a bug.

---

## Part 2: Deploying the Frontend to Vercel

### Why Vercel
Built specifically for frontend frameworks like Vite/React, free tier, auto-deploys on every GitHub push.

### Step 1: Code change needed first

The frontend's API client was hardcoded to use `/api` — which only works locally because `vite.config.js` proxies that path to `localhost:5000`. In production, there's no such proxy, so the code needed to read the backend's real URL from an environment variable instead.

**File changed:** `src/api/client.js`

Before:
```javascript
import axios from "axios";

const client = axios.create({
  baseURL: "/api",
});
```

After:
```javascript
import axios from "axios";

// In development, requests to /api are proxied to localhost:5000 (see vite.config.js).
// In production, set VITE_API_URL to the deployed backend's full URL.
const baseURL = import.meta.env.VITE_API_URL
  ? `${import.meta.env.VITE_API_URL}/api`
  : "/api";

const client = axios.create({
  baseURL,
});
```

This means: locally, nothing changes (still uses the `/api` proxy). In production, if `VITE_API_URL` is set, it builds the full URL to the live backend instead.

**Committed and pushed this change:**
```
git add src/api/client.js
git commit -m "Support configurable API URL for production deployment"
git push
```

### Step 2: Import project into Vercel

- Signed up at vercel.com with GitHub
- **Add New... → Project** → imported `sales-inventory-frontend`
- Vercel auto-detected the **Vite** framework preset — defaults were correct:
  - Build Command: `npm run build`
  - Output Directory: `dist`

### Step 3: Added the environment variable

Before deploying, expanded **Environment Variables** and added:

| Key | Value |
|---|---|
| `VITE_API_URL` | `https://sales-inventory-backend-eygx.onrender.com` |

(Did **not** use Vercel's "Import .env" option here, since the local `.env` file doesn't contain this variable at all — it's a production-only value, not something used in local dev.)

### Step 4: Deployed

Clicked **Deploy**. Build succeeded, got a live URL:
```
https://sales-inventory-frontend-sigma.vercel.app
```

### Issue hit: Login failed on the live site

Tried logging in on the deployed frontend — got "Login failed. Check your credentials." even with correct credentials.

**Debugging with browser DevTools (F12 → Console/Network tab):**
Found the actual requests were going to:
```
https://sales-inventory-frontend-sigma.vercel.app/api/auth/login → 404 (Not Found)
```

This revealed the request was going to the **frontend's own domain**, not the Render backend — meaning `VITE_API_URL` wasn't actually being applied, and the code was falling back to the plain `/api` path (which doesn't exist as a route on Vercel, hence the 404).

**Root cause found:** checked the actual file on GitHub (`github.com/.../sales-inventory-frontend/src/api/client.js`) and it still showed the **old** hardcoded version:
```javascript
const client = axios.create({
  baseURL: "/api",
});
```
The code edit had been made locally but never actually got committed and pushed before Vercel's first build ran — so Vercel built the old version regardless of the environment variable being correctly set in its own dashboard.

**Fix:**
1. Re-applied the `client.js` edit locally (shown above)
2. This time, confirmed the push actually went through:
   ```
   git add src/api/client.js
   git commit -m "Support configurable API URL for production deployment"
   git push
   ```
   ```
   To https://github.com/SusaineRico/sales-inventory-frontend.git
      162eb6a..924ed0b  main -> main
   ```
3. Vercel auto-detected the new commit and triggered a fresh deploy automatically (GitHub-connected projects redeploy on every push to `main`, no manual trigger needed)
4. Waited ~1 minute for the rebuild, then tried logging in again on the live URL — worked.

**Lesson:** Vite environment variables are baked into the app at **build time**, not read at runtime. This means both the *code* that reads `import.meta.env.VITE_API_URL` and the *platform-side variable itself* must both be in place **before** the build runs — setting the variable in Vercel does nothing if the code deployed doesn't actually reference it yet. Always verify the deployed code matches what you intended, by checking the file directly on GitHub, rather than assuming a local save automatically made it to production.

---

## Summary: Full Deploy Checklist (for next time)

1. **Backend first:**
   - Push backend to GitHub
   - Create Render Web Service, connect repo
   - Add `MONGO_URI`, `JWT_SECRET`, `PORT` as environment variables
   - Deploy, verify the root URL returns the expected JSON response
   - Confirm Atlas Network Access allows `0.0.0.0/0`

2. **Frontend, before deploying:**
   - Make sure the API client reads the backend URL from an environment variable (not hardcoded), and that this code is **actually committed and pushed** — verify on GitHub directly, not just locally
   - Push to GitHub

3. **Deploy frontend:**
   - Import repo into Vercel
   - Add `VITE_API_URL` pointing to the live backend URL
   - Deploy
   - Test login/API calls on the live site using browser DevTools (Network tab) if anything fails — check exactly which URL the failing request went to, that's usually the fastest way to spot a misconfigured environment variable

4. **After any further code changes:** just `git push` — both Render and Vercel redeploy automatically on new commits to `main`.

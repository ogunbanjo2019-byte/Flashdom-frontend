# Flashdoom frontend

## Routes and Live Server

Open `index.html` with VS Code Live Server for a frontend preview. Login is `/`; the dedicated Create Account page is `/signup`. The Create Account form submits to `${FLASHDOOM_API_BASE}/api/auth/register`, or same-origin `/api/auth/register` when the API base is empty.

## Connect to Render

Edit root `config.js` (and `public/config.js` for Vite/backend hosting) and set the backend origin, no trailing slash:

```js
window.FLASHDOOM_API_BASE = "https://YOUR-BACKEND.onrender.com";
```

Redeploy the Static Site. In the backend Render Web Service Environment, set `FRONTEND_ORIGIN` to the exact frontend origin, e.g. `https://YOUR-FRONTEND.onrender.com`. The backend allows credentialed requests only from configured exact origins.

For a separate Render Static Site, add a **Rewrite** rule `/signup` → `/index.html` so direct visits and reloads work. If one Node Web Service hosts both UI and API, the backend's SPA fallback already serves `/signup`; leave the API base empty.

Account registration requires the Node API, a database, and SMTP verification email. Without SMTP, the app reports that email is not configured rather than simulating a successful registration.

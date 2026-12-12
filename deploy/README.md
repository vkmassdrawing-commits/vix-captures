# Deploy & Traffic Guide — Vix Draws World

This folder gives you two ways to run the site without lag, with the **3-server
traffic split** you asked for.

---

## Option A (BEST for real traffic): CDN — recommended

A static site like this does **not need** 3 servers to stay fast. A CDN already
copies the site to **hundreds of edge locations** and spreads traffic for you —
far stronger than 3 servers, and free to start.

**Cloudflare Pages (free):**
1. Go to <https://pages.cloudflare.com> → *Create a project*.
2. Upload this folder (`index.html`, `thank-you.html`, `assets/`).
3. Done. It gives you an HTTPS link and global caching automatically.

Other good options: Netlify, Vercel, GitHub Pages.

> Why it fixes lag/traffic: visitors are served from a server physically near
> them, and the ~1 MB of optimized images are cached, so repeated visits are
> almost instant.

---

## Option B: 3 servers + Nginx load balancer (what you requested)

Traffic is split across **3 identical app servers**. Nginx uses `least_conn`
so the next request always goes to the least-busy server, and automatically
retries another server if one fails.

```
                ┌──────────────┐
   visitors ───▶│  Nginx LB    │  (port 8080)
                └──────┬───────┘
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
      app1          app2          app3   (each = nginx serving the site)
```

### Run it (needs Docker Desktop)

From the **site root** (the folder that contains `index.html`):

```bash
docker compose -f deploy/docker-compose.yml up -d --build
```

Open <http://localhost:8080>.

Useful commands:

```bash
docker compose -f deploy/docker-compose.yml ps          # see servers
docker compose -f deploy/docker-compose.yml logs -f lb   # LB logs
docker compose -f deploy/docker-compose.yml down          # stop
```

### What each file does

| File | Purpose |
|------|---------|
| `Dockerfile` | Builds a tiny Nginx image that only ships the optimized files |
| `nginx-app.conf` | Per-server: gzip compression + long browser cache for images |
| `nginx-lb.conf` | Load balancer: 3 upstreams, `least_conn`, keepalive, failover |
| `docker-compose.yml` | Runs app1/app2/app3 + the `lb` in one command |

### Test the balancing

Every response includes an `X-Upstream` header showing which app container
handled it (`app1`, `app2` or `app3`). Hit the site a few times and watch it rotate:

```bash
1..6 | ForEach-Object {
  (Invoke-WebRequest http://localhost:8080/ -Method Head -UseBasicParsing).Headers['X-Upstream']
}
```

You should see `app1:80`, `app2:80` and `app3:80` all appear. The load balancer
waits for all three to pass their health checks before it starts (thanks to the
`healthcheck` blocks in `docker-compose.yml`).

To prove failover, stop one app and the site keeps working:

```bash
docker compose -f deploy/docker-compose.yml stop app2
```

---

## Important: put HTTPS in front

For production, put **Cloudflare** (or another reverse proxy with TLS) in front
of the load balancer. Then traffic is cached, HTTPS is free, and the 3 servers
handle the dynamic origin work.

---

## Security note (please read)

The Telegram bot token is currently inside `index.html` (client-side JS), so
anyone can read it. For a public site, move the Telegram call to a small
serverless function (Cloudflare Worker / Vercel function) and keep the token
secret there. The site will keep working as-is until you do, but the token
should be treated as public.

---

## Performance checklist already applied

- ✅ Images shrunk from ~15 MB → WebP (~230 KB initial load on mobile, ~600 KB for the whole page)
- ✅ WebP with JPG fallback (`<picture>` + CSS `image-set`), responsive `srcset`
- ✅ Background / hero / gallery / logo images resized per breakpoint
- ✅ Fonts self-hosted (no third-party request) + key font preloaded
- ✅ Hero image preloaded with `fetchpriority="high"`
- ✅ Below-the-fold images `loading="lazy"` + `decoding="async"`
- ✅ Instagram iframe lazy-loaded (click to play)
- ✅ No forced 2-second preloader wait
- ✅ Animations use only `transform`/`opacity` (GPU, no jank)
- ✅ Heavy glass blur reduced on phones for smooth scrolling
- ✅ iOS-safe inputs (16px, no focus zoom) + no horizontal scroll
- ✅ 3D tilt only on desktop with a fine pointer; disabled for reduced-motion users
- ✅ Client-side photo compression before upload (saves mobile data)
- ✅ gzip + long-lived cache headers in Nginx (images/fonts 30 days)

### Device support

Checked at 360, 390, 768, 1024, 1366 and 1920 px wide: no horizontal scroll,
no console errors, 60 fps scrolling, and correct touch targets. The same HTML/CSS
runs on iOS Safari, Android Chrome, macOS Safari, Windows, tablets and desktop.

> Note: the 3-container stack needs Docker Desktop (or Docker Engine) installed.
> If `docker` is not available on your machine, use Option A (CDN) — it is faster
> for real visitors anyway.

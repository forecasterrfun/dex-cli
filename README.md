# forecasterr

**Powering Ethereum Infrastructure** — an open-source toolset that simplifies the setup and management of Ethereum & Gnosis nodes through a user-friendly graphical interface.

This repository contains the landing page / website for the forecasterr project.

- Website: built with a single `index.html` (React via CDN, Tailwind via CDN, zero build step)
- Social: [x.com/forecasterrfun](https://x.com/forecasterrfun)
- Code: [github.com/forecasterrfun](https://github.com/forecasterrfun)
- Token: [gmgn.ai](https://gmgn.ai)

---

## What's in this folder

```
forecasterr/
├─ index.html              ← landing page (React + Tailwind, no build needed)
├─ dashboard.html          ← full-page operator dashboard demo (standalone)
├─ manifest.webmanifest    ← PWA manifest
├─ vercel.json             ← caching headers for Vercel
├─ favicon.ico / .png      ← favicon
├─ apple-touch-icon.png    ← iOS home-screen icon
├─ icon-192.png, icon-512.png ← PWA icons
├─ logo.png                ← master logo (used for favicon generation)
└─ README.md               ← this file
```

---

## 🚀 Deploy in 10 minutes (no Git, no terminal, no git bash)

### Step 1 — Create a GitHub account
1. Go to **https://github.com/signup** and create a free account if you don't have one.
2. Verify your email.

### Step 2 — Create a new repository on GitHub.com
1. Click the **+** icon in the top-right of GitHub → **New repository**.
2. Repository name: `forecasterr` (or anything you like).
3. Set it to **Public**.
4. Do **NOT** check "Add a README file" (we have our own).
5. Click **Create repository**.

### Step 3 — Upload this folder's files via the web UI
1. On the empty repo page, click the link **"uploading an existing file"**.
   (It's a link in the line: *"Get started by creating a new file or uploading an existing file"*.)
2. Unzip `forecasterr.zip` on your computer first.
3. Open the unzipped folder, select **ALL files inside** (Ctrl+A / Cmd+A), and drag them onto the GitHub upload area.
   ⚠️ Important: drag the **contents** of the folder, NOT the folder itself. GitHub should show `index.html`, `favicon.ico`, etc. in the upload list — not just `forecasterr/`.
4. Scroll down, type a commit message like `initial upload`.
5. Click **Commit changes**.

You should now see all your files listed in the repo.

### Step 4 — Deploy to Vercel
1. Go to **https://vercel.com/signup** and sign up with your GitHub account (easiest option — click "Continue with GitHub").
2. On the Vercel dashboard, click **Add New → Project**.
3. You'll see a list of your GitHub repos. Find `forecasterr` and click **Import**.
4. On the configuration screen:
   - **Framework Preset**: leave as **Other** (or it may auto-detect as "Other/Static").
   - **Root Directory**: leave as `./`
   - **Build Command**: leave blank (it's a static site).
   - **Output Directory**: leave blank.
5. Click **Deploy**.
6. Wait ~30 seconds. Vercel will give you a live URL like `https://forecasterr-xxxx.vercel.app`.

🎉 **Your site is live.** Share the URL.

### Step 5 (optional) — Add a custom domain
1. In your Vercel project → **Settings** → **Domains**.
2. Type your domain (e.g. `forecasterr.fun`) and click **Add**.
3. Vercel will show you DNS records to add at your registrar (Namecheap, GoDaddy, Cloudflare, etc.).
4. Copy those records into your domain's DNS settings.
5. Vercel auto-issues HTTPS within minutes.

---

## 🔁 Updating the site later

To change anything (text, colors, links):

1. On GitHub, open `index.html` in the repo.
2. Click the **pencil icon** ✏️ (top right of the file view) to edit in the browser.
3. Make your changes.
4. Scroll down → **Commit changes**.
5. Vercel **automatically redeploys** within ~20 seconds. No terminal needed.

---

## 🧩 Features on the site

- ✅ Animated red grid background with floating nodes
- ✅ Glowing "forecasterr" hero with shimmer effect
- ✅ Products grid: forecasterrLabs, Launcher, forecasterrPlus, Fungi
- ✅ Capabilities grid (8 features)
- ✅ Tabbed use-cases section (Solo Staker, DVT Operator, Developer, Data Scientist)
- ✅ **Demo mode**: interactive fake terminal + dashboard view
- ✅ **Full-page operator dashboard** at `/dashboard.html` — sidebar nav, 6 KPIs, live effectiveness chart, live alerts feed, 4-node grid, MEV relay rankings, DVT clusters, proposals table
- ✅ X / GitHub / Buy Coin / Connect Wallet buttons in header
- ✅ **Solana wallet connect** (Phantom) — works on desktop and mobile
- ✅ Fully responsive — mobile hamburger menu, fluid typography
- ✅ PWA ready — installable on mobile home screens
- ✅ Favicon + Open Graph tags for nice link previews

---

## 💼 Wallet connect

The "Connect Wallet" button uses the browser's injected `window.solana` provider (Phantom). When a user clicks:

- If Phantom **is installed**: triggers the connect popup. On approval, shows short address (`Abc…xYz`).
- If Phantom **is not installed**: opens `phantom.app` in a new tab so the user can install it.

No private keys ever leave the user's browser. No backend required.

---

## 🙋 FAQ

**Q: Do I need Node.js / npm?**
No. Everything runs from `index.html` via CDN.

**Q: Can I edit without coding?**
Yes — the text, links, and color variables are all in plain `index.html`. Use GitHub's pencil-icon editor.

**Q: Where do I change the X / GitHub / Buy Coin links?**
Search for `forecasterrfun` or `gmgn.ai` in `index.html` — you'll find every link in a few seconds.

**Q: License?**
GPL-3.0 — use it, fork it, ship it.

---

Made with 🔴 for the people running the chain.

# Reforge KB — Chat Proxy Server

A lightweight proxy that forwards chat requests from the Reforge KB HTML app to the Anthropic API, keeping your API key secret on the server.

---

## Deploy to Railway (recommended — free tier)

1. Go to [railway.app](https://railway.app) and sign up with GitHub
2. Click **New Project → Deploy from GitHub repo**
3. Upload this folder or push it to a GitHub repo first (see below)
4. Once deployed, go to **Variables** and add:
   ```
   ANTHROPIC_API_KEY = sk-ant-your-key-here
   ```
5. Railway will give you a public URL like `https://reforge-proxy-production.up.railway.app`
6. Copy that URL into the HTML file (see "Update the HTML" below)

### Push to GitHub first (easiest way to deploy)

```bash
cd reforge-proxy
git init
git add .
git commit -m "Initial proxy"
# Create a repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/reforge-proxy.git
git push -u origin main
```

---

## Deploy to Render (alternative — also free)

1. Go to [render.com](https://render.com) and sign up
2. Click **New → Web Service → Connect a repository**
3. Set:
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
4. Add environment variable: `ANTHROPIC_API_KEY = sk-ant-your-key-here`
5. Copy the public URL Render gives you

---

## Update the HTML file

Once deployed, open `reforge_kb_v3.html` and find this line:

```javascript
const PROXY_URL = 'YOUR_PROXY_URL_HERE';
```

Replace `YOUR_PROXY_URL_HERE` with your Railway or Render URL, e.g.:

```javascript
const PROXY_URL = 'https://reforge-proxy-production.up.railway.app';
```

Save the file and share it — anyone who opens it can now use the chat.

---

## Local testing

```bash
npm install
ANTHROPIC_API_KEY=sk-ant-your-key node server.js
```

Then set `PROXY_URL = 'http://localhost:3000'` in the HTML temporarily.

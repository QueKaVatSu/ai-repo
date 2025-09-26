# AI Coding Assistant – Backend (Vercel via GitHub)

This is a **minimal serverless backend** that proxies your requests to the Hugging Face Inference API.
Token is kept **server-side**. No CLI required.

## How to deploy (no terminal)

1. Create a new **GitHub** repository (private recommended).
2. Upload these files as-is (via GitHub web UI):  
   - `api/generate.js` (this file is the serverless function)
3. Go to **vercel.com → New Project → Import Git Repository** → select your repo → **Deploy**.
4. After deployment you’ll get a URL like:  
   `https://your-project.vercel.app`

## Connect your existing frontend

On your frontend host (InfinityFree), set the backend URL in `assets/js/config.js`:

```js
window.BACKEND_URL = "https://your-project.vercel.app";
```

Now your frontend will call: `https://your-project.vercel.app/api/generate`

### Optional
You can change the default model via Vercel env var:
- `HF_MODEL = Qwen/Qwen2.5-7B-Instruct`

> Security note: In production you should keep secrets in env vars. Here the token is hardcoded **only** to remove the need for env setup during your tests.

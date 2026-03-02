# 🚀 StarzAI Chess Frontend - Railway Deployment

## Quick Deploy to Railway

1. **Create a new service in Railway**
2. **Connect this repository** 
3. **Select the `starzai-frontend` branch**
4. **Railway will auto-detect and deploy!**

## Environment Variables Required

Set these in Railway dashboard:

```bash
VITE_API_URL=<your-backend-url>
# Example: https://starzai-backend.up.railway.app
```

## What Gets Deployed

- ✅ React + TypeScript + Vite frontend
- ✅ Optimized production build
- ✅ Responsive chess UI
- ✅ TailwindCSS styling
- ✅ StarzAI branding

## Build Configuration

Railway will:
1. Run `npm install`
2. Run `npm run build`
3. Serve with `npm run preview`

## Post-Deployment

After deployment, you'll get a URL like:
```
https://starzai-frontend-production.up.railway.app
```

Update your backend CORS settings to allow this URL!

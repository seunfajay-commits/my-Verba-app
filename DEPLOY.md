# Vercel Deployment Instructions

## Quick Deploy (Recommended)

1. **Go to Vercel Dashboard**: https://vercel.com/new
2. **Import Git Repository**: 
   - Click "Import Git Repository"
   - Select: `https://github.com/seunfajay-commits/mobile-app-blueprint`
   - Or search for: `seunfajay-commits/mobile-app-blueprint`
3. **Configure Project**:
   - Framework Preset: Vite (auto-detected)
   - Build Command: `npm run build` (auto-detected)
   - Output Directory: `dist` (auto-detected)
   - Install Command: `npm install` (auto-detected)
4. **Add Environment Variables** (if needed):
   - Add your Supabase URL and keys if required
5. **Deploy**: Click "Deploy"

## Using Vercel CLI

If you have Node.js installed:

```bash
# Install Vercel CLI globally
npm install -g vercel

# Login to Vercel
vercel login

# Deploy to production
vercel --prod
```

## Project Configuration

The project is already configured with:
- ✅ `vercel.json` - SPA routing and caching headers
- ✅ `package.json` - Build scripts ready
- ✅ `vite.config.ts` - Optimized for production

## After Deployment

Your app will be live at: `https://your-project-name.vercel.app`

You can also set up a custom domain in Vercel dashboard.


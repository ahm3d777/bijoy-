# 🔧 Cloudflare Pages Deployment Fix Guide

## Common Issues & Solutions

### Issue 1: Build Fails or App Shows Blank Page

#### Solution A: Configure Build Settings in Cloudflare Dashboard

When you connect your GitHub repository to Cloudflare Pages, make sure you set these EXACT settings:

**Framework preset:** None (or Vite if available)
**Build command:** `npm run build`
**Build output directory:** `dist`
**Root directory:** (leave empty)

#### Solution B: Add Node Version Configuration

Cloudflare Pages might use an older Node.js version by default. Add a `.node-version` file:

**Create `.node-version` file in your project root:**
```
18.17.0
```

Or add it to your package.json:
```json
{
  "engines": {
    "node": ">=18.0.0"
  }
}
```

#### Solution C: Set Environment Variable in Cloudflare

1. Go to your Cloudflare Pages project
2. Settings → Environment variables
3. Add: `NODE_VERSION` = `18` (or `20`)

---

### Issue 2: "Failed to Compile" or Module Errors

This usually happens because of:
- Missing dependencies
- Incorrect file paths
- Case-sensitive imports

#### Fix: Add a `_headers` file to dist folder

Create `public/_headers` in your project (Vite will copy it to dist):

```
/*
  X-Content-Type-Options: nosniff
  X-Frame-Options: DENY
  X-XSS-Protection: 1; mode=block
```

---

### Issue 3: Files Not Found / 404 Errors

This happens with Single Page Applications (SPA) routing.

#### Fix: Add `_redirects` file

Create `public/_redirects` in your project root:

```
/* /index.html 200
```

This tells Cloudflare to serve index.html for all routes.

---

### Issue 4: Assets Not Loading (CSS/JS 404)

#### Check 1: Verify vite.config.js base path

For Cloudflare Pages, your base path should be `/`:

```javascript
export default defineConfig({
  plugins: [react()],
  base: '/', // Important!
  build: {
    outDir: 'dist',
    sourcemap: false
  }
});
```

#### Check 2: Ensure proper HTML script reference

In `index.html`, make sure the script reference is correct:
```html
<script type="module" src="/main.jsx"></script>
```

---

### Issue 5: Git Repository Issues

When manually uploading files to GitHub from your PC:

#### Checklist:
- [ ] All files are committed (check .gitignore isn't blocking important files)
- [ ] `node_modules` is NOT uploaded (should be in .gitignore)
- [ ] `dist` is NOT uploaded (Cloudflare builds this)
- [ ] All source files (src, components, etc.) ARE uploaded
- [ ] package.json and package-lock.json ARE uploaded

---

## 🚀 Step-by-Step Cloudflare Pages Setup

### Step 1: Clean Your GitHub Repository

```bash
# On your local machine
git rm -rf --cached node_modules dist
echo "node_modules/" >> .gitignore
echo "dist/" >> .gitignore
echo ".DS_Store" >> .gitignore
git add .
git commit -m "Clean up repository"
git push
```

### Step 2: Set Up Cloudflare Pages

1. Go to https://dash.cloudflare.com
2. Click "Workers & Pages" in the left sidebar
3. Click "Create application" → "Pages" tab
4. Click "Connect to Git"
5. Authorize GitHub access
6. Select your repository

### Step 3: Configure Build Settings

**IMPORTANT:** Use these EXACT settings:

```
Production branch: main (or master)
Build command: npm run build
Build output directory: dist
Root directory: (leave blank)
Environment variables: NODE_VERSION = 18
```

### Step 4: Deploy

Click "Save and Deploy"

The first build takes 2-3 minutes. Watch the build logs for any errors.

---

## 🐛 Debugging Build Failures

### Check Build Logs

In Cloudflare Pages:
1. Go to your project
2. Click "View details" on the failed deployment
3. Check the build log

### Common Error Messages and Fixes

#### Error: "Cannot find module 'vite'"
**Fix:** Cloudflare couldn't install dependencies. Check that `package.json` and `package-lock.json` are committed to GitHub.

#### Error: "JavaScript heap out of memory"
**Fix:** Add environment variable: `NODE_OPTIONS` = `--max-old-space-size=4096`

#### Error: "SyntaxError" or "Unexpected token"
**Fix:** Update Node version. Add `.node-version` file with `18.17.0`

#### Error: Assets not found after successful build
**Fix:** 
1. Add `public/_redirects` file
2. Check `base: '/'` in vite.config.js
3. Verify file paths use forward slashes `/`

---

## ✅ Pre-Deployment Checklist

Before pushing to GitHub and deploying:

- [ ] Test build locally: `npm run build`
- [ ] Preview build locally: `npm run preview`
- [ ] Check that `dist` folder is created with all files
- [ ] Verify package.json has all dependencies
- [ ] Ensure .gitignore excludes node_modules and dist
- [ ] Add `.node-version` file
- [ ] Add `public/_redirects` file
- [ ] Verify vite.config.js has `base: '/'`
- [ ] All files committed and pushed to GitHub

---

## 🎯 Quick Fix Command Sequence

If your deployment is failing, try this sequence:

```bash
# 1. Clean everything
rm -rf node_modules package-lock.json dist .vite

# 2. Fresh install
npm install

# 3. Test build locally
npm run build

# 4. If successful, commit and push
git add .
git commit -m "Fix deployment configuration"
git push

# 5. Redeploy in Cloudflare (automatic)
```

---

## 📁 Required Files Checklist

Make sure these files exist in your GitHub repository:

```
✅ package.json
✅ package-lock.json
✅ vite.config.js
✅ index.html
✅ main.jsx
✅ App.jsx
✅ (all component files)
✅ index.css
✅ tailwind.config.js
✅ postcss.config.js
✅ .node-version (add this)
✅ public/_redirects (add this)
❌ node_modules (should NOT be here)
❌ dist (should NOT be here)
```

---

## 🔄 Force Rebuild

If changes aren't reflecting:

### In Cloudflare Dashboard:
1. Go to Deployments
2. Click "..." on the latest deployment
3. Click "Retry deployment"

### Or commit a small change:
```bash
# Make a small change to force rebuild
echo "# Updated" >> README.md
git add README.md
git commit -m "Force rebuild"
git push
```

---

## 🌐 Custom Domain Setup

After successful deployment:

1. Cloudflare Pages → Your project → Custom domains
2. Click "Set up a custom domain"
3. Enter your domain
4. Follow DNS configuration instructions

---

## 📞 Still Having Issues?

Check:
1. Cloudflare status page: https://www.cloudflarestatus.com
2. Build logs in Cloudflare dashboard
3. Browser console for JavaScript errors
4. Network tab for failed requests

---

## 🎉 Successful Deployment Indicators

You'll know it worked when:
- ✅ Build log shows "Success: Assets built"
- ✅ Your site URL loads without errors
- ✅ The converter functions properly
- ✅ All buttons and features work
- ✅ No console errors in browser DevTools

---

## 💡 Pro Tips

1. **Always test locally first**: `npm run build && npm run preview`
2. **Use meaningful commit messages**: Helps debug deployment history
3. **Watch the build logs**: They tell you exactly what went wrong
4. **Enable build notifications**: Get email/Slack alerts for failures
5. **Use preview deployments**: Every PR gets its own preview URL

---

Need more help? Share your Cloudflare build logs and I can provide specific guidance!

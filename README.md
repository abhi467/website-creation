# The Beacon Website - Vercel Deployment Guide

## 🚀 Quick Deploy to Vercel

### Method 1: Vercel CLI (Recommended)

1. **Install Vercel CLI** (if not installed):
```bash
npm i -g vercel
```

2. **Deploy**:
```bash
cd beacon-deploy
vercel
```

3. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Select your account
   - Link to existing project? **N**
   - What's your project's name? **the-beacon** (or any name)
   - In which directory is your code located? **./** 
   - Want to override settings? **N**

4. Your site will be live! 🎉

---

### Method 2: Vercel Dashboard (Easiest)

1. Go to [vercel.com](https://vercel.com)
2. Click **"Add New Project"**
3. Select **"Import Git Repository"** OR **"Deploy from Template"**

**Option A: Without Git**
- Click on **"Browse"** or drag and drop this entire `beacon-deploy` folder
- Vercel will auto-detect it as a static site
- Click **"Deploy"**

**Option B: With GitHub**
- Push this folder to GitHub first
- Connect your GitHub repository
- Vercel will auto-deploy

---

### Method 3: Drag & Drop (Super Easy!)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the entire `beacon-deploy` folder to the upload area
3. Wait for deployment
4. Done! ✅

---

## 📁 File Structure

```
beacon-deploy/
├── index.html          # Main website file
├── vercel.json         # Vercel configuration
├── package.json        # Project metadata
└── README.md          # This file
```

---

## ⚠️ Common Errors & Solutions

### Error: "No index.html found"
**Solution**: Make sure `index.html` exists in the root folder

### Error: "Build failed"
**Solution**: This is a static site, no build needed. Check `vercel.json` is present

### Error: "Routes not working"
**Solution**: The `vercel.json` file handles routing. Make sure it exists

### Error: "Fonts not loading"
**Solution**: We're using Google Fonts CDN - check internet connection

---

## 🔧 Customization

### Change Colors
Open `index.html` and find the CSS section at top. Colors are defined in the `<style>` tag.

### Change Content
Edit the text directly in `index.html`. All content is in plain HTML.

### Change Contact Info
Search for contact details in `index.html` and update:
- Phone number
- Email
- Address

---

## 📱 Testing Locally

```bash
# Option 1: Python
python3 -m http.server 8000

# Option 2: Node.js
npx serve

# Then open: http://localhost:8000
```

---

## 🌐 Live URL

After deployment, Vercel will give you:
- Production URL: `https://the-beacon.vercel.app` (or your custom domain)
- Preview URLs for each deployment

---

## 💡 Tips

1. **Custom Domain**: Add custom domain in Vercel dashboard → Settings → Domains
2. **Analytics**: Enable Vercel Analytics for visitor tracking
3. **SSL**: Automatic HTTPS - no configuration needed
4. **Updates**: Just redeploy to update the site

---

## 🆘 Need Help?

- Vercel Docs: https://vercel.com/docs
- Support: https://vercel.com/support

---

**Created with ❤️ for The Beacon**

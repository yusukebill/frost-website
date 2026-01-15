# Frost - Frozen and Perishable Logistics Intelligence

A static website for Frost, an AI-powered platform for frozen and perishable logistics.

## 🚀 Hosting on GitHub Pages (Free!)

### Option 1: Quick Deploy via GitHub UI

1. **Create a GitHub Repository**
   - Go to [github.com](https://github.com) and click "New repository"
   - Name it `frost-website` (or any name you prefer)
   - Make it public
   - Don't initialize with README (we already have files)

2. **Upload Files**
   - Click "uploading an existing file" on the empty repo page
   - Drag and drop all files from this folder
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Under "Source", select "Deploy from a branch"
   - Select `main` branch and `/ (root)` folder
   - Click Save

4. **Access Your Site**
   - Wait 1-2 minutes for deployment
   - Your site will be live at: `https://yourusername.github.io/frost-website/`

### Option 2: Deploy via Command Line

```bash
# Navigate to this folder
cd /path/to/frostcopy

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit"

# Add your GitHub repo as remote (replace with your repo URL)
git remote add origin https://github.com/yourusername/frost-website.git

# Push to GitHub
git push -u origin main
```

Then enable GitHub Pages in repository Settings → Pages.

## 📁 File Structure

```
frostcopy/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # Interactive features
└── README.md       # This file
```

## 🎨 Customization

### Changing Colors
Edit the CSS variables at the top of `styles.css`:

```css
:root {
    --primary: #7c3aed;        /* Main purple color */
    --primary-light: #ede9fe;  /* Light purple for backgrounds */
    --primary-dark: #5b21b6;   /* Dark purple for hover states */
    /* ... more variables */
}
```

### Changing Content
Edit `index.html` to update:
- Company name and logo
- Headlines and descriptions
- Contact information
- Navigation links

## 🌐 Custom Domain (Optional)

Want to use your own domain (e.g., `www.frost.io`)?

1. In your GitHub repo, go to Settings → Pages
2. Under "Custom domain", enter your domain
3. Add these DNS records at your domain registrar:
   - **A Record**: Point `@` to `185.199.108.153`
   - **A Record**: Point `@` to `185.199.109.153`
   - **A Record**: Point `@` to `185.199.110.153`
   - **A Record**: Point `@` to `185.199.111.153`
   - **CNAME**: Point `www` to `yourusername.github.io`

## 📱 Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Smooth scroll navigation
- ✅ Mobile hamburger menu
- ✅ Scroll animations
- ✅ Fast loading (no frameworks)
- ✅ SEO friendly
- ✅ Clean, modern design

## 💰 Cost Comparison

| Platform | Monthly Cost |
|----------|-------------|
| Webflow | $14-39/month |
| **GitHub Pages** | **FREE** |
| Netlify (free tier) | FREE |
| Vercel (free tier) | FREE |

## 🛠️ Tech Stack

- HTML5
- CSS3 (with CSS Variables)
- Vanilla JavaScript
- Google Fonts (DM Sans)

No build tools, frameworks, or dependencies required!

## 📄 License

This is your website - do whatever you want with it!


# 🚀 Website Deployment Guide

Complete guide to deploy your Affiliate Gaming website online.

---

## Option 1: Netlify (Recommended - Easiest)

### Step 1: Prepare Files
1. Create a folder called `website-affiliate`
2. Put all files inside this folder
3. Ensure `index.html` is in the root folder

### Step 2: Connect to Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click "Sign up" and create account
3. Click "New site from Git" or drag-drop your folder
4. Drag and drop your folder directly onto Netlify
5. Site is live within seconds!

### Step 3: Connect Your Domain
1. In Netlify dashboard, click "Domain settings"
2. Click "Add custom domain"
3. Enter your domain name (e.g., affiliategaming.com)
4. Netlify will provide DNS settings
5. Update DNS at your domain registrar
6. Wait 24-48 hours for propagation

### Pros:
- Free SSL certificate
- Automatic HTTPS
- Global CDN
- Simple deployment
- Free tier is generous

### Cons:
- Limited to static sites
- No database support

---

## Option 2: GitHub Pages (Free)

### Step 1: Create GitHub Account
1. Go to [github.com](https://github.com)
2. Sign up for free account
3. Verify email

### Step 2: Create Repository
1. Click "New Repository"
2. Name: `username.github.io` (replace username with your GitHub username)
3. Make it public
4. Click "Create repository"

### Step 3: Upload Files
**Option A: Using Git (Recommended)**
```bash
# Install Git from git-scm.com
# Navigate to your project folder
cd website-affiliate

# Initialize git
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit"

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git

# Push to GitHub
git push -u origin main
```

**Option B: Direct Upload**
1. Go to your repository on GitHub
2. Click "Add file" > "Upload files"
3. Drag and drop your files
4. Click "Commit changes"

### Step 4: Enable GitHub Pages
1. Go to repository Settings
2. Scroll to "GitHub Pages"
3. Select "main" branch as source
4. Site is live at `https://username.github.io/`

### Step 5: Connect Custom Domain
1. In GitHub Settings > Pages
2. Enter your custom domain
3. Click "Save"
4. Update DNS at registrar with GitHub's IP addresses
5. Check "Enforce HTTPS"

### Pros:
- Completely free
- GitHub integrated
- Version control

### Cons:
- Takes longer to set up
- Requires Git knowledge
- Less control over deployment

---

## Option 3: Traditional Web Hosting

### Step 1: Choose Hosting Provider
Popular options:
- **Bluehost** - $2.95/month (GoDaddy subsidiary)
- **SiteGround** - $3.99/month (great support)
- **DreamHost** - $2.99/month (ICANN recommended)
- **HostGator** - $2.75/month (budget friendly)
- **Namecheap** - $2.88/month (good domain + hosting)

### Step 2: Sign Up & Get Access
1. Sign up for hosting plan
2. Create cPanel account
3. Receive FTP credentials
4. Receive control panel login

### Step 3: Upload Files via FTP
**Using FileZilla (Free):**
1. Download FileZilla from [filezilla-project.org](https://filezilla-project.org)
2. Open FileZilla
3. Go to File > Site Manager
4. Create new site:
   - Host: Your FTP server (from host provider)
   - Username: Your FTP username
   - Password: Your FTP password
5. Click "Connect"
6. Navigate to `public_html` folder
7. Drag and drop your files

**Using cPanel File Manager:**
1. Log into cPanel
2. Click "File Manager"
3. Navigate to `public_html`
4. Upload files directly

### Step 4: Point Domain
1. If domain from same provider: Already pointed (no action needed)
2. If domain from different provider:
   - Get nameservers from hosting provider
   - Login to domain registrar
   - Update nameservers
   - Wait 24-48 hours

### Step 5: Install SSL Certificate
1. Most hosts provide free SSL (Let's Encrypt)
2. Login to cPanel
3. Click "AutoSSL" or "SSL/TLS"
4. Install certificate (usually automatic)
5. Update all links to use HTTPS

### Pros:
- Full control
- Cheap options available
- Works for static and dynamic sites

### Cons:
- Need to manage FTP/cPanel
- More technical setup
- Support varies by provider

---

## Option 4: Vercel (Modern Alternative)

### Step 1: Sign Up
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub account

### Step 2: Create Project
1. Click "New Project"
2. Either:
   - Import from GitHub, OR
   - Deploy from local folder
3. Select your repository

### Step 3: Deploy
1. Vercel automatically deploys
2. Gets live URL instantly
3. Automatic redeployment on push

### Step 4: Custom Domain
1. In project settings > Domains
2. Add your domain
3. Update DNS records
4. Auto HTTPS enabled

### Pros:
- Very fast performance
- Automatic deployments
- GitHub integration
- Free tier

### Cons:
- GitHub account required
- Less control than traditional hosting

---

## Domain Registration

### Where to Buy Domains
1. **GoDaddy** - Largest registrar, $0.99 first year
2. **Namecheap** - Budget friendly, good support
3. **Bluehost** - Often bundled with hosting
4. **Google Domains** - Simple interface
5. **Porkbun** - Affordable, good reputation

### Domain Selection Tips
- Keep it short and memorable
- Include main keyword if possible
- Avoid numbers and hyphens
- Check availability on social media
- Avoid trademarked terms

### Domain Pricing
- .com: $8-12/year
- .net: $8-10/year
- .org: $8-10/year
- Other TLDs: $5-30/year
- New TLDs (.app, .io): $10-20/year

---

## Setting Up Custom Email

### Using Hosting Provider Email
1. Login to cPanel
2. Click "Email Accounts"
3. Create email (e.g., info@yourdomain.com)
4. Set up forwarding to your personal email

### Using Gmail with Custom Domain
1. Get Google Workspace (formerly G Suite)
2. Add your domain
3. Verify DNS records
4. Create Gmail accounts with your domain
5. Cost: ~$12/user/month

### Using Catch-All Email
1. In cPanel > Email
2. Create catch-all address
3. All emails to any@domain.com forward to your email

---

## SSL/HTTPS Setup

### Why SSL is Important
- ✅ Encrypts user data
- ✅ Improves SEO ranking
- ✅ Shows trust/security icon
- ✅ Required by browsers

### Automatic Setup
- Netlify: Automatic
- GitHub Pages: Automatic (enforce in settings)
- Traditional Hosting: Usually free with Let's Encrypt
- Vercel: Automatic

### Manual Setup (if needed)
1. Let's Encrypt (Free):
   - Most hosts support automatic setup
   - Some hosts charge extra
   - Takes 5-10 minutes

2. Paid Certificates:
   - DigiCert, GoDaddy, etc.
   - $50-100/year
   - Usually not necessary

---

## Performance Optimization

### After Launch, Optimize:

1. **Enable Compression:**
   - Gzip compression in hosting
   - Reduces file sizes 50-70%

2. **Minify Files:**
   - Minify CSS and JavaScript
   - Reduces file size ~30%

3. **Enable Caching:**
   - Browser caching
   - Server-side caching
   - CDN caching (Netlify does this)

4. **Image Optimization:**
   - Compress images
   - Use modern formats (WebP)
   - Lazy load images

5. **Monitor Speed:**
   - Use Google PageSpeed Insights
   - Aim for >90 score
   - Test on mobile

---

## Maintenance Checklist

### Monthly
- [ ] Check for broken links
- [ ] Review analytics
- [ ] Update content if needed
- [ ] Test responsive design

### Quarterly
- [ ] Update copyright year
- [ ] Check SSL certificate validity
- [ ] Review security
- [ ] Test affiliate links

### Annually
- [ ] Renew domain
- [ ] Update affiliate programs
- [ ] Review site design
- [ ] Plan improvements

---

## Troubleshooting

### Issue: Site shows error after upload
- [ ] Check all files uploaded to correct folder
- [ ] Verify index.html is in root
- [ ] Check file permissions (should be readable)
- [ ] Check browser cache (Ctrl+Shift+Del)

### Issue: Links appear broken
- [ ] Ensure relative paths are correct
- [ ] Check file names match (case-sensitive on Linux)
- [ ] Verify CSS/JS files loaded
- [ ] Check browser console for errors

### Issue: Styling looks different online
- [ ] Clear browser cache
- [ ] Check CSS file uploaded
- [ ] Verify CSS paths are relative
- [ ] Check for CSS conflicts

### Issue: Forms not working
- [ ] Remember: This is static HTML
- [ ] Need backend for form processing
- [ ] Use Formspree, Netlify Forms, or similar
- [ ] Add simple backend if needed

### Issue: Mobile looks wrong
- [ ] Check viewport meta tag in HTML
- [ ] Test on real mobile device
- [ ] Use Chrome DevTools mobile view
- [ ] Verify CSS media queries

---

## Using Netlify Forms

For form submissions without backend:

1. Add `netlify` attribute to form:
```html
<form name="contact" method="POST" netlify>
  <input type="email" name="email" required>
  <textarea name="message"></textarea>
  <button type="submit">Send</button>
</form>
```

2. Deploy to Netlify
3. Forms automatically processed
4. Check Netlify dashboard for submissions

---

## Security Best Practices

1. **Use HTTPS always** - Check "enforce HTTPS"
2. **Regular backups** - Save copies of your files
3. **Update content regularly** - Shows site is active
4. **Monitor traffic** - Use Google Analytics
5. **Protect admin access** - Use strong passwords
6. **No sensitive data** - Never put passwords in code
7. **Add privacy policy** - Required by law
8. **Update copyright** - Update year regularly

---

## Analytics Setup

### Google Analytics
1. Go to [analytics.google.com](https://analytics.google.com)
2. Create account
3. Get tracking ID (G-XXXXX)
4. Add to your website:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXX');
</script>
```
5. Verify tracking working
6. View reports after 24-48 hours

### Netlify Analytics (if hosting on Netlify)
- Built-in analytics available
- No extra code needed
- Privacy-focused
- Shows traffic sources

---

## Disaster Recovery

### Backup Your Files
1. Always keep local copy
2. Use Git for version control
3. Use cloud backup (Dropbox, OneDrive)
4. Download backups monthly

### If Site Goes Down
1. Check hosting status page
2. Contact hosting support
3. Restore from backup
4. Update DNS if needed
5. Test thoroughly before going live

---

## Summary: Quick Start

### Fastest Way (5 minutes)
1. Go to Netlify.com
2. Drag-drop your folder
3. Get free domain
4. DONE! 🎉

### Best Value (10 minutes)
1. Get domain from Namecheap ($2.88)
2. Get hosting from Bluehost ($2.95)
3. Upload via FTP
4. Connect domain
5. Wait 24-48 hours for DNS

### Most Control (20 minutes)
1. Create GitHub account
2. Upload files to GitHub
3. Enable GitHub Pages
4. Get domain
5. Update DNS
6. Wait 24-48 hours

---

## Next Steps After Launch

1. **Submit to Search Engines:**
   - Google Search Console
   - Bing Webmaster Tools

2. **Add to Social Media:**
   - Create social links
   - Share on platforms
   - Build audience

3. **Monitor Performance:**
   - Check Google Analytics
   - Track affiliate clicks
   - Monitor page speed

4. **Keep Updating:**
   - Add new content
   - Update promotions
   - Keep site fresh

---

**Choose your deployment method and get your site live today!**

Good luck! 🚀

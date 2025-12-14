# GitHub Pages Deployment Guide

This guide will help you deploy your Ecobuild website to GitHub Pages for free hosting.

## 🚀 Quick Start

### 1. Prepare Your Repository

1. Create a new GitHub repository named `ecobuild-website` (or your preferred name)
2. Make sure the repository is **public** (required for free GitHub Pages)
3. Clone the repository to your local machine

### 2. Upload Your Files

Copy all the website files to your repository:

```bash
# If you haven't cloned yet
git clone https://github.com/yourusername/ecobuild-website.git
cd ecobuild-website

# Copy your website files here
# Then add, commit, and push
git add .
git commit -m "Add Ecobuild website"
git push origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on **Settings** tab
3. Scroll down to the **GitHub Pages** section
4. Under "Source", select **Deploy from a branch**
5. Choose **main** branch and **/ (root)** folder
6. Click **Save**

### 4. Access Your Website

Your website will be available at:
```
https://yourusername.github.io/ecobuild-website
```

It may take a few minutes for the site to be initially deployed.

## Custom Domain (Optional)

### Using a Custom Domain

1. **Add CNAME file** in your repository root:
   ```
   echo "yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. **Configure DNS** at your domain registrar:
   - Add a CNAME record: `www` → `yourusername.github.io`
   - Or an A record for root domain to GitHub Pages IPs

3. **Update GitHub Pages settings**:
   - In repository Settings > GitHub Pages
   - Enter your custom domain
   - Enforce HTTPS (recommended)

## Local Development

Before deploying, test locally:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Visit `http://localhost:8000` to preview.

## SEO Optimization

Your website includes:

- **Meta tags** for search engines
- **Open Graph** tags for social sharing
- **Semantic HTML5** structure
- **Responsive** design
- **Fast loading** optimization

## Troubleshooting

### Common Issues

1. **404 Errors**
   - Ensure `index.html` is in the root
   - Check file names are case-sensitive

2. **Styles Not Loading**
   - Verify CSS file paths are correct
   - Check file permissions

3. **GitHub Pages Not Working**
   - Repository must be public
   - Wait up to 10 minutes for initial deployment
   - Check GitHub Actions for deployment errors

### Debugging

- Use browser Developer Tools (F12)
- Check Network tab for failed requests
- Validate HTML/CSS with online tools
- Test on multiple devices/browsers

## Performance Tips

1. **Optimize Images**
   - Use WebP format when possible
   - Compress images before uploading

2. **Minimize Files**
   - Consider minifying CSS/JS for production
   - Remove unused code

3. **Enable Caching**
   - GitHub Pages automatically handles caching
   - Use appropriate cache headers

## Updating Your Website

To make changes:

1. Edit your files locally
2. Commit and push to GitHub:
   ```bash
   git add .
   git commit -m "Update website content"
   git push origin main
   ```
3. Changes will be automatically deployed

## Support

- **GitHub Pages Documentation**: https://docs.github.com/en/pages
- **GitHub Community**: https://github.community/
- **Stack Overflow**: Use `github-pages` tag

---

## 🎉 Success!

Your Ecobuild website is now live and helping to promote sustainable construction solutions!

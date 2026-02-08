# GitHub Pages Deployment Guide for iCoder

This guide will help you deploy your iCoder website to GitHub Pages in minutes.

## Step-by-Step Instructions

### Step 1: Commit Your Changes

```bash
cd /workspaces/icoder
git add .
git commit -m "Add iCoder Bootstrap website"
```

### Step 2: Push to GitHub

```bash
git push origin main
```

### Step 3: Enable GitHub Pages in Repository Settings

1. Go to your GitHub repository: **https://github.com/kmahima138-glitch/icoder**
2. Click on **Settings** (gear icon at the top right)
3. Scroll down to **Pages** section (usually on the left sidebar)
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

### Step 4: Access Your Live Site

Your website will be available at:
- **https://kmahima138-glitch.github.io/icoder/**

> **Note**: GitHub Pages may take a few minutes to build and deploy your site. If you don't see it immediately, wait a few moments and refresh the browser.

## Understanding the URL Structure

- **Repository Name-based (Project Pages)**: `https://username.github.io/repository-name/`
  - Example: `https://kmahima138-glitch.github.io/icoder/`
  
- **User/Organization Pages**: `https://username.github.io/`
  - Requires repository named `username.github.io`

Your setup uses **Project Pages** format.

## Troubleshooting

### Site Shows 404 Error
1. Make sure GitHub Pages is enabled in Settings → Pages
2. Check that the branch and folder are correctly selected
3. Wait a few minutes for deployment to complete
4. Check the deployment status under Settings → Pages → Deployments

### Links Not Working
- All HTML files are using relative links (e.g., `href="about.html"`)
- Make sure all files are in the root directory
- Don't modify the link structure if hosting as a project repository

### Images Not Loading
- Images should be in the root directory alongside HTML files
- All images are already included in this project
- Verify file names match exactly (case-sensitive on GitHub)

## Custom Domain (Optional)

To use a custom domain:

1. Create a `CNAME` file in the root directory with your domain name:
   ```
   yourdomain.com
   ```

2. Configure your domain registrar's DNS settings:
   - Add A record pointing to GitHub Pages IP
   - Or add CNAME record pointing to `kmahima138-glitch.github.io`

3. In repository Settings → Pages, enable HTTPS

## Updating Your Site

After making changes locally:

```bash
# Make your changes to HTML/CSS files

# Commit the changes
git add .
git commit -m "Update: your changes here"

# Push to GitHub
git push origin main
```

Changes will be published within seconds to minutes.

## Performance Tips

1. **Optimize Images**: Compress images before uploading to reduce file size
2. **Minify Code**: Use minification tools for CSS/JavaScript in production
3. **Enable Caching**: GitHub Pages uses CDN caching automatically
4. **Monitor Build Times**: Check Settings → Pages → Deployments for build status

## Further Customization

- See `README.md` for detailed project information
- Edit HTML files to customize content
- Update `_config.yml` for Jekyll theme customization
- Add custom CSS by creating a `style.css` file

## Need Help?

- Check GitHub Pages documentation: https://docs.github.com/en/pages
- Visit GitHub Community Support: https://github.com/orgs/community/discussions
- Review the main README.md for feature details

---

**Your website is now live!** 🎉

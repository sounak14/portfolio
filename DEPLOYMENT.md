# GitHub Deployment Guide

This guide will help you deploy your portfolio website to GitHub and host it using GitHub Pages.

## Prerequisites

Before you begin, make sure you have:
- A GitHub account (create one at https://github.com if you don't have one)
- Git installed on your computer (download from https://git-scm.com/downloads)

## Step 1: Install Git (If Not Already Installed)

1. Download Git from: https://git-scm.com/downloads
2. Run the installer and follow the installation wizard
3. After installation, open a new PowerShell window
4. Verify installation by running: `git --version`

## Step 2: Configure Git (First Time Only)

Open PowerShell and run these commands with your information:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Step 3: Initialize Git Repository

Navigate to your project folder and initialize Git:

```powershell
cd d:\Repo\profile
git init
git add .
git commit -m "Initial commit: Professional portfolio website"
```

## Step 4: Create GitHub Repository

1. Go to https://github.com and log in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Fill in the details:
   - **Repository name**: `portfolio` (or any name you prefer)
   - **Description**: "My professional portfolio website"
   - **Visibility**: Public (required for free GitHub Pages)
   - **DO NOT** initialize with README, .gitignore, or license (we already have these)
5. Click "Create repository"

## Step 5: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Run these in PowerShell:

```powershell
cd d:\Repo\profile
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Step 6: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" section in the left sidebar
4. Under "Source", select:
   - **Branch**: main
   - **Folder**: /src (or root if you want to move index.html to root)
5. Click "Save"
6. Wait a few minutes for deployment

## Step 7: Access Your Website

Your website will be available at:
```
https://YOUR_USERNAME.github.io/portfolio/
```

If you used `/src` folder, it will be:
```
https://YOUR_USERNAME.github.io/portfolio/src/
```

## Option: Use Root Directory for Cleaner URL

If you want a cleaner URL without `/src/`, you can:

1. Move all files from `src/` to the root directory:
   ```powershell
   cd d:\Repo\profile
   Move-Item -Path "src\*" -Destination "." -Force
   Remove-Item -Path "src" -Force
   ```

2. Commit and push changes:
   ```powershell
   git add .
   git commit -m "Move files to root directory"
   git push
   ```

3. In GitHub Pages settings, select **Folder**: / (root)

## Updating Your Website

Whenever you make changes to your website:

```powershell
cd d:\Repo\profile
git add .
git commit -m "Description of your changes"
git push
```

GitHub Pages will automatically rebuild and deploy your site within a few minutes.

## Custom Domain (Optional)

If you want to use a custom domain like `www.sounakmondal.com`:

1. Purchase a domain from a domain registrar
2. In your repository, create a file named `CNAME` in the root with your domain:
   ```
   www.sounakmondal.com
   ```
3. Configure your domain's DNS settings to point to GitHub Pages
4. In GitHub Pages settings, enter your custom domain

## Troubleshooting

### Git Not Found
- Make sure Git is installed and you've opened a new PowerShell window after installation
- Verify with: `git --version`

### Permission Denied
- Make sure you're logged into GitHub
- Use HTTPS URL or set up SSH keys

### 404 Error on GitHub Pages
- Wait a few minutes after enabling GitHub Pages
- Check that the correct branch and folder are selected
- Verify that `index.html` is in the correct location

### Changes Not Showing
- Wait a few minutes for GitHub Pages to rebuild
- Clear your browser cache (Ctrl + Shift + R)
- Check that you pushed your changes: `git status`

## Quick Reference Commands

```powershell
# Check status
git status

# Add all changes
git add .

# Commit changes
git commit -m "Your message"

# Push to GitHub
git push

# Pull latest changes
git pull

# View commit history
git log --oneline
```

## Next Steps

1. Install Git if not already installed
2. Run the commands in Step 3 to initialize your repository
3. Create a GitHub repository (Step 4)
4. Connect and push your code (Step 5)
5. Enable GitHub Pages (Step 6)
6. Share your portfolio URL!

---

**Need Help?**
- GitHub Pages Documentation: https://pages.github.com/
- Git Documentation: https://git-scm.com/doc
- GitHub Support: https://support.github.com/

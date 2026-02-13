# 🚀 Quick Deployment Guide for GitHub Pages

Follow these simple steps to get your memorial website live on GitHub Pages.

## Prerequisites

- A GitHub account (create one at https://github.com if you don't have one)
- Git installed on your computer

## Step-by-Step Deployment

### 1️⃣ Create a New Repository on GitHub

1. Go to https://github.com and sign in
2. Click the green **"New"** button or the **"+"** icon → **"New repository"**
3. Fill in the details:
   - **Repository name**: `patriarch-tribute` (or any name you prefer)
   - **Description**: "Memorial tribute for Bro. Raphael Chukwuemeka Madugba"
   - **Visibility**: Choose **Public**
   - ✅ **Do NOT** check "Add a README file"
4. Click **"Create repository"**

### 2️⃣ Push Your Code to GitHub

Open Terminal (Mac/Linux) or Command Prompt (Windows), navigate to the project folder, and run these commands:

```bash
# Navigate to the project folder
cd /Users/ikediezeonyeforo/patriarch-tribute-website

# Initialize git repository
git init

# Add all files to git
git add .

# Create your first commit
git commit -m "Initial commit: Memorial tribute website"

# Add your GitHub repository as remote
# Replace YOUR_USERNAME and YOUR_REPO_NAME with your actual GitHub username and repo name
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Example:**
If your GitHub username is `johnsmith` and you named your repo `patriarch-tribute`, the command would be:
```bash
git remote add origin https://github.com/johnsmith/patriarch-tribute.git
```

### 3️⃣ Enable GitHub Pages

1. Go to your repository on GitHub (https://github.com/YOUR_USERNAME/YOUR_REPO_NAME)
2. Click on **"Settings"** (tab at the top)
3. In the left sidebar, click **"Pages"**
4. Under **"Build and deployment"**:
   - **Source**: Select **"Deploy from a branch"**
   - **Branch**: Select **"main"** and **"/ (root)"**
5. Click **"Save"**

### 4️⃣ Access Your Live Website

After 2-5 minutes, your website will be live at:

```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

For example: `https://johnsmith.github.io/patriarch-tribute/`

You'll see a green checkmark and the URL at the top of the Pages settings when it's ready.

## 🔄 Making Updates

After your site is live, to make changes:

1. Edit your files locally
2. Commit and push changes:

```bash
git add .
git commit -m "Update: description of your changes"
git push
```

The website will automatically update within 1-2 minutes!

## 🆘 Troubleshooting

### Issue: Git is not recognized
**Solution**: Install Git from https://git-scm.com/downloads

### Issue: Permission denied (publickey)
**Solution**: Use HTTPS instead of SSH, or set up SSH keys: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

### Issue: Website not loading
**Solution**: 
- Wait a few more minutes (can take up to 10 minutes)
- Check that GitHub Pages is enabled in Settings → Pages
- Ensure the branch is set to `main` and folder to `/ (root)`
- Check the Actions tab for build errors

### Issue: Images not showing
**Solution**: 
- Check that the image path in `index.html` matches the file location
- Ensure all files were pushed to GitHub (check your repository files)

## 📞 Need Help?

- GitHub Pages Documentation: https://docs.github.com/en/pages
- GitHub Support: https://support.github.com/

---

**May this digital memorial serve as a lasting tribute. 🕊️**

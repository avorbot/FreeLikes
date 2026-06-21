# Deployment Guide for FreeLiker

This guide will walk you through deploying FreeLiker to Firebase Hosting and GitHub.

## Quick Start Deployment

### Step 1: Install Firebase CLI

```bash
npm install -g firebase-tools
```

### Step 2: Login to Firebase

```bash
firebase login
```

### Step 3: Initialize Firebase

```bash
firebase init
```

When prompted:
- **Which Firebase features?** → Select: `Hosting: Configure files for Firebase Hosting`
- **Use an existing project?** → Select your Firebase project
- **Public directory?** → Type: `dist`
- **Configure as single-page app?** → `Yes`
- **Set up automatic builds?** → `No`

### Step 4: Build the Project

```bash
npm run build
```

### Step 5: Deploy to Firebase

```bash
firebase deploy
```

Your app will be live at: `https://YOUR_PROJECT_ID.web.app`

## GitHub Repository Setup

### Initialize Git

```bash
git init
git add .
git commit -m "Initial commit: FreeLiker - Free Social Media Growth Platform"
```

### Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `freeliker`
3. Description: "100% Free Social Media Growth Platform - Similar to 99liker.com but completely free"
4. Visibility: Public or Private
5. **Do NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

### Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/freeliker.git
git branch -M main
git push -u origin main
```

## Continuous Deployment with GitHub Actions

### Create GitHub Actions Workflow

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Firebase Hosting

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install Dependencies
        run: npm ci
      
      - name: Build
        run: npm run build
      
      - name: Deploy to Firebase
        uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          channelId: live
          projectId: YOUR_FIREBASE_PROJECT_ID
```

### Add Firebase Service Account Secret

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Click **Settings** (gear icon) → **Project settings**
4. Go to **Service accounts** tab
5. Click **Generate new private key**
6. Save the JSON file
7. Open the JSON file and copy its contents
8. Go to your GitHub repository
9. Click **Settings** → **Secrets and variables** → **Actions**
10. Click **New repository secret**
11. Name: `FIREBASE_SERVICE_ACCOUNT`
12. Value: Paste the entire JSON content
13. Click **Add secret**

### Add Project ID Secret

1. In the same Secrets page
2. Click **New repository secret**
3. Name: `FIREBASE_PROJECT_ID`
4. Value: Your Firebase project ID
5. Click **Add secret**

## Custom Domain Setup (Optional)

### In Firebase Console

1. Go to **Hosting** in Firebase Console
2. Click **Add custom domain**
3. Enter your domain (e.g., `freeliker.com`)
4. Follow the DNS configuration instructions
5. Add the DNS records to your domain registrar
6. Wait for verification (can take up to 48 hours)
7. Enable SSL certificate

### Recommended DNS Records

```
Type: A
Name: @
Value: [Firebase IP addresses]

Type: CNAME
Name: www
Value: [your-project].web.app
```

## Environment Variables

For production, consider using environment variables:

1. Create `.env.production` file:
```
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

2. Update `src/firebase/config.ts` to use environment variables:
```typescript
const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
};
```

3. Add `.env.production` to `.gitignore` (already done)

## Post-Deployment Checklist

- [ ] Test user registration
- [ ] Test user login
- [ ] Test order placement
- [ ] Test dashboard functionality
- [ ] Verify Firebase security rules
- [ ] Set up Firebase usage alerts
- [ ] Enable email verification in Firebase Auth
- [ ] Test on mobile devices
- [ ] Test on different browsers
- [ ] Set up Google Analytics (optional)

## Monitoring and Analytics

### Firebase Analytics

1. Enable Analytics in Firebase Console
2. Add Analytics to your app (optional)
3. View user engagement in Firebase Console

### Firebase Performance Monitoring

1. Install Firebase Performance:
```bash
npm install firebase
```

2. Initialize in `src/firebase/config.ts`:
```typescript
import { getPerformance } from 'firebase/performance';
const performance = getPerformance(app);
```

## Troubleshooting

### Build Errors

```bash
# Clear cache and rebuild
rm -rf node_modules dist
npm install
npm run build
```

### Firebase Deploy Errors

```bash
# Check Firebase CLI version
firebase --version

# Update if needed
npm install -g firebase-tools@latest

# Re-login
firebase logout
firebase login
```

### CORS Issues

Make sure your Firebase security rules allow the necessary operations.

### 404 Errors on Refresh

This is normal for SPAs. The rewrite rule in `firebase.json` handles this.

## Support

For issues:
1. Check Firebase Console logs
2. Review browser console errors
3. Verify Firebase configuration
4. Check Firestore security rules

---

**Happy Deploying! 🚀**

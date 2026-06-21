# FreeLiker - 100% Free Social Media Growth Platform

A modern, responsive web application similar to 99liker.com and bantego.com, but completely free for users. Built with React, Vite, Tailwind CSS, and Firebase.

## 🚀 Features

- **100% Free Services** - No hidden fees or subscriptions
- **Multiple Platforms** - Instagram, TikTok, Facebook, YouTube, Twitter, Telegram
- **Various Services** - Followers, Likes, Views, Comments, Subscribers
- **User Authentication** - Secure Firebase Authentication
- **Real-time Dashboard** - Track all your orders
- **Responsive Design** - Beautiful UI/UX with green and orange gradients
- **Instant Delivery** - Orders processed immediately

## 🛠️ Tech Stack

- **Frontend**: React 19, Vite, Tailwind CSS 4
- **Backend**: Firebase (Auth, Firestore, Functions, Hosting)
- **Routing**: React Router DOM
- **Icons**: Lucide React
- **TypeScript**: Full type safety

## 📋 Prerequisites

- Node.js 18+ and npm
- Firebase account (free tier works perfectly)
- GitHub account (for version control)

## 🔧 Firebase Setup

### 1. Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Enter project name: `freeliker` (or your preferred name)
4. Follow the setup wizard

### 2. Enable Authentication

1. In Firebase Console, go to **Authentication**
2. Click "Get Started"
3. Enable **Email/Password** sign-in method
4. Save changes

### 3. Create Firestore Database

1. Go to **Firestore Database**
2. Click "Create Database"
3. Start in **Test Mode** (we'll add security rules later)
4. Choose a location closest to your users

### 4. Get Firebase Configuration

1. Go to **Project Settings** (gear icon)
2. Scroll down to "Your apps"
3. Click the web icon (</>) to add a web app
4. Register your app with a nickname
5. Copy the `firebaseConfig` object

### 5. Update Configuration

Open `src/firebase/config.ts` and replace the placeholder values:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
};
```

### 6. Set Up Firestore Security Rules

Go to **Firestore Database** > **Rules** and add:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Users can read their own orders, create new orders
    match /orders/{orderId} {
      allow read: if request.auth != null && 
        resource.data.userId == request.auth.uid;
      allow create: if request.auth != null && 
        request.resource.data.userId == request.auth.uid;
    }
  }
}
```

## 🚀 Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🌐 Firebase Hosting Deployment

### 1. Install Firebase CLI

```bash
npm install -g firebase-tools
```

### 2. Login to Firebase

```bash
firebase login
```

### 3. Initialize Firebase in Your Project

```bash
firebase init
```

Select:
- **Hosting**: Configure files for Firebase Hosting
- Use existing project: Select your project
- **Public directory**: `dist`
- **Configure as single-page app**: Yes
- **Set up automatic builds and deploys with GitHub**: No (we'll do this manually)

### 4. Build and Deploy

```bash
# Build the project
npm run build

# Deploy to Firebase Hosting
firebase deploy
```

Your app will be live at: `https://YOUR_PROJECT_ID.web.app`

## 📦 GitHub Setup

### 1. Initialize Git Repository

```bash
git init
git add .
git commit -m "Initial commit: FreeLiker app"
```

### 2. Create GitHub Repository

1. Go to [GitHub](https://github.com/)
2. Click "New Repository"
3. Name: `freeliker`
4. Make it **Public** or **Private** (your choice)
5. Don't initialize with README (we already have one)

### 3. Push to GitHub

```bash
git remote add origin https://github.com/YOUR_USERNAME/freeliker.git
git branch -M main
git push -u origin main
```

### 4. Enable GitHub Actions (Optional)

Create `.github/workflows/deploy.yml` for automatic deployments:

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
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: '${{ secrets.GITHUB_TOKEN }}'
          firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
          channelId: live
          projectId: YOUR_PROJECT_ID
```

Add your Firebase service account key to GitHub Secrets:
1. Go to Firebase Console > Project Settings > Service Accounts
2. Generate new private key
3. Save the JSON file
4. In GitHub repo: Settings > Secrets > Actions > New repository secret
5. Name: `FIREBASE_SERVICE_ACCOUNT`
6. Value: Paste the entire JSON content

## 📁 Project Structure

```
freeliker/
├── src/
│   ├── components/
│   │   └── Navbar.tsx
│   ├── firebase/
│   │   └── config.ts
│   ├── pages/
│   │   ├── LandingPage.tsx
│   │   ├── Login.tsx
│   │   ├── Signup.tsx
│   │   ├── Services.tsx
│   │   ├── Order.tsx
│   │   └── Dashboard.tsx
│   ├── types/
│   │   └── index.ts
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
├── public/
├── index.html
├── package.json
├── README.md
└── firebase.json (after firebase init)
```

## 🎨 Customization

### Change Brand Colors

Edit the gradient classes in components:
- Green: `from-green-500` to `from-green-600`
- Orange: `to-orange-500` to `to-orange-600`

### Add More Services

Edit the `services` array in:
- `src/pages/Services.tsx`
- `src/pages/Order.tsx`

### Modify Welcome Bonus

In `src/pages/Signup.tsx`, change the initial coins:
```typescript
coins: 1000, // Change this value
```

## 🔒 Security Considerations

1. **Never commit Firebase config with real keys** - Use environment variables in production
2. **Implement rate limiting** - Add Firebase Functions to prevent abuse
3. **Add email verification** - Enable in Firebase Authentication settings
4. **Monitor usage** - Set up Firebase usage alerts
5. **Add CAPTCHA** - For order submissions to prevent bots

## 📈 Future Enhancements

- [ ] Add Firebase Cloud Functions for order processing
- [ ] Implement email notifications
- [ ] Add admin panel for managing orders
- [ ] Integrate with real SMM APIs
- [ ] Add referral system
- [ ] Implement daily coin rewards
- [ ] Add social sharing features
- [ ] Create mobile app with React Native

## 📄 License

MIT License - Feel free to use this for personal or commercial projects.

## 🤝 Support

For issues or questions:
1. Check the Firebase Console for errors
2. Review Firebase security rules
3. Ensure all configuration values are correct
4. Check browser console for error messages

---

**Built with ❤️ using React, Vite, Tailwind CSS, and Firebase**

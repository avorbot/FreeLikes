# FreeLiker - Quick Start Guide

## 🚀 Get Started in 5 Minutes

### 1. Clone or Download the Project

```bash
# If using Git
git clone https://github.com/YOUR_USERNAME/freeliker.git
cd freeliker

# Or download and extract the ZIP file
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up Firebase

#### A. Create Firebase Project
1. Go to https://console.firebase.google.com/
2. Click "Add Project"
3. Name it `freeliker` (or your choice)
4. Follow the setup wizard

#### B. Enable Authentication
1. Go to **Authentication** → **Get Started**
2. Enable **Email/Password** sign-in method

#### C. Create Firestore Database
1. Go to **Firestore Database** → **Create Database**
2. Start in **Test Mode**
3. Choose your region

#### D. Get Configuration
1. Go to **Project Settings** (gear icon)
2. Scroll to "Your apps"
3. Click web icon (</>) to add web app
4. Copy the `firebaseConfig` object

#### E. Update Configuration File
Open `src/firebase/config.ts` and replace:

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

### 4. Run Locally

```bash
npm run dev
```

Open http://localhost:5173 in your browser

### 5. Deploy to Firebase

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize (select your project)
firebase init

# Build
npm run build

# Deploy
firebase deploy
```

Your app is now live at: `https://YOUR_PROJECT_ID.web.app`

## 📱 Features

✅ **100% Free** - No payment required, ever!
✅ **Multiple Platforms** - Instagram, TikTok, Facebook, YouTube, Twitter, Telegram
✅ **Various Services** - Followers, Likes, Views, Subscribers, Members
✅ **User Accounts** - Secure Firebase authentication
✅ **Dashboard** - Track all your orders
✅ **Welcome Bonus** - 1,000 free coins on signup
✅ **Daily Rewards** - 100 free coins every day
✅ **Responsive Design** - Works on all devices
✅ **Beautiful UI** - Green and orange gradient theme

## 🎨 Customization

### Change Colors
Edit Tailwind classes in components:
- Green gradient: `from-green-500` to `from-green-600`
- Orange gradient: `to-orange-500` to `to-orange-600`

### Modify Welcome Bonus
In `src/pages/Signup.tsx`:
```typescript
coins: 1000, // Change this value
```

### Add More Services
Edit the `services` array in:
- `src/pages/Services.tsx`
- `src/pages/Order.tsx`

## 📁 Project Structure

```
freeliker/
├── src/
│   ├── components/      # React components
│   ├── firebase/        # Firebase configuration
│   ├── pages/           # Page components
│   ├── types/           # TypeScript types
│   └── App.tsx          # Main app component
├── functions/           # Firebase Cloud Functions
├── public/              # Static assets
├── firebase.json        # Firebase config
├── firestore.rules      # Database security rules
└── package.json         # Dependencies
```

## 🔧 Common Commands

```bash
# Development
npm run dev              # Start dev server

# Production
npm run build            # Build for production
npm run preview          # Preview production build

# Firebase
firebase login           # Login to Firebase
firebase init            # Initialize Firebase
firebase deploy          # Deploy to Firebase
firebase functions:deploy # Deploy Cloud Functions
```

## 🛡️ Security

Before going live, update Firestore security rules in `firestore.rules`:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /orders/{orderId} {
      allow read: if request.auth != null && resource.data.userId == request.auth.uid;
      allow create: if request.auth != null && request.resource.data.userId == request.auth.uid;
    }
  }
}
```

Deploy rules:
```bash
firebase deploy --only firestore:rules
```

## 📈 Next Steps

1. **Test Everything** - Create account, place orders, check dashboard
2. **Update Firebase Config** - Replace placeholder values
3. **Deploy to Firebase** - Make it live
4. **Set Up GitHub** - Version control and CI/CD
5. **Add Custom Domain** - Professional branding
6. **Monitor Usage** - Set up Firebase alerts
7. **Gather Feedback** - Improve based on user input

## 🆘 Troubleshooting

### Build Fails
```bash
rm -rf node_modules dist
npm install
npm run build
```

### Firebase Deploy Fails
```bash
firebase logout
firebase login
firebase deploy
```

### Can't Login/Signup
- Check Firebase Authentication is enabled
- Verify Email/Password provider is active
- Check browser console for errors

### Orders Not Showing
- Verify Firestore Database is created
- Check security rules allow read/write
- Ensure user is authenticated

## 📞 Support

For issues:
1. Check [README.md](README.md) for detailed docs
2. Check [DEPLOYMENT.md](DEPLOYMENT.md) for deployment guide
3. Review Firebase Console logs
4. Check browser console errors

---

**Ready to grow social media for free? Let's go! 🚀**

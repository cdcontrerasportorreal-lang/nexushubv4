# NEXUS HUB - Netlify Deployment with Firebase

## How to Deploy to Netlify

### Option 1: Drag & Drop (Easiest)
1. Go to [netlify.com](https://netlify.com) and sign up/login
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the entire `nexus-hub-netlify` folder into the upload area
4. Wait for deployment to complete
5. Your site will be live!

### Option 2: Git Integration
1. Push this folder to GitHub/GitLab/Bitbucket
2. In Netlify, click "Add new site" → "Import from Git"
3. Connect your repository
4. Netlify will auto-deploy

## Firebase Setup (IMPORTANT!)

Before deploying, you MUST set up Firestore Database in Firebase Console:

1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Select your project: `nexushubv4-1e6b9`
3. Click "Firestore Database" in the left menu
4. Click "Create database"
5. Select a location (closest to your users)
6. Choose "Start in test mode" or set up production rules
7. **IMPORTANT**: Set Firestore Rules to allow public read AND write access:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

This allows everyone to read and write the content (you can add authentication later for security).

## Owner Mode
- Default password: `admin123`
- Scroll to bottom to access Owner Mode
- Edit page content and save changes
- **Changes are saved to Firebase (cloud) and sync in real-time to all users!**

## Customization
- Edit `index.html` to change the owner password (line 313)
- Add your scripts using Owner Mode or edit the HTML directly
- Firebase is already configured with your project credentials

## Discord Link
- Currently set to: https://discord.gg/NSQVk9rvhf
- Edit in HTML if needed

## Files Included
- `index.html` - Main page file with Firebase integration
- `README.md` - This file

## Support
For issues or questions, join our Discord: https://discord.gg/NSQVk9rvhf

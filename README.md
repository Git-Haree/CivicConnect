# CivicConnect

A simple web application for reporting and tracking local civic issues like potholes, garbage, broken streetlights, water leakage, and drainage problems.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript (ES6)
- Firebase Realtime Database (stores report data — free Spark plan)
- ImgBB API (free image hosting for photo uploads)
- Firebase Hosting (serves the website — free Spark plan)

## Setup Instructions

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Realtime Database**: Build → Realtime Database → Create Database → Start in test mode
3. Get a free ImgBB API key: sign up at [imgbb.com](https://imgbb.com), then go to [api.imgbb.com](https://api.imgbb.com) to get your key
4. Copy your Firebase config from Project Settings > General > Your apps
5. Open `js/firebase-config.js` and replace:
   - The Firebase placeholder values with your real config
   - `YOUR_IMGBB_API_KEY_HERE` with your ImgBB API key

## Realtime Database Rules (for development/demo)

In Firebase Console → Realtime Database → Rules tab, set:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

## Deploying to Firebase Hosting

1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize hosting: `firebase init hosting`
   - Select your Firebase project
   - Set the public directory to `.` (current directory)
   - Say **No** to single-page app rewrite
   - Say **No** to overwriting index.html
4. Deploy: `firebase deploy`

## File Structure

```
CivicConnect/
├── index.html
├── report.html
├── view-reports.html
├── css/
│   ├── style.css
│   ├── report.css
│   └── view-reports.css
├── js/
│   ├── firebase-config.js
│   ├── report.js
│   └── view-reports.js
├── assets/
│   └── .gitkeep
└── README.md
```

## Features

- Submit civic issue reports with category, description, location, and optional photo
- View all reports sorted by newest first
- Filter reports by category and status
- Update report status (Reported / In Progress / Resolved) for demo purposes

## Note

This project is built for demonstration and learning purposes. There is no authentication or access control. All data is publicly readable and writable. Do not use open security rules in a production application.
"# CivicConnect" 

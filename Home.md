Return Pocket — Setup Guide
Welcome to the Return Pocket setup guide! This page explains how to get the app running locally with your own Supabase project and keys.

Prerequisites
Node.js (v18+ recommended)

Ionic CLI: npm install -g @ionic/cli

Android Studio (for emulator testing)

Supabase account (free)

1. Clone the Repo
bash
Copy
Edit
git clone https://github.com/your-username/return-pocket.git
cd return-pocket
npm install
🔐 2. Set Up Supabase

📁 3. Environment Config
In src/environments/environment.ts, paste your keys:

ts
Copy
Edit
export const environment = {
  production: false,
  supabaseUrl: 'https://your-project.supabase.co',
  supabaseKey: 'your-anon-key'
};
Do the same in environment.prod.ts if building for production.

4. Capacitor Setup (for native features)
bash
Copy
Edit
ionic build
npx cap add android
npx cap sync
5. Run the App
Web (Dev Mode)
bash
Copy
Edit
ionic serve
Android Emulator
bash
Copy
Edit
npx cap open android
Then run it via Android Studio or:

bash
Copy
Edit
npx cap run android
Notes
Uses SQLite for offline storage.

Uses local notifications via Capacitor for reminders.

OCR is handled via Tesseract.js.

Barcode scanning uses Capacitor’s Barcode Scanner plugin.

🙌 Credits
Built by Nora and Eric.

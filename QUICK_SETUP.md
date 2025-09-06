# 🚀 Quick Database Setup Guide

## Current Status
Your application is now configured to work with both:
- ✅ **Local Storage** (temporary - data disappears on refresh)
- ⚠️ **Supabase Database** (permanent - needs setup)

## To Fix Data Persistence (5 minutes):

### Step 1: Create Supabase Account
1. Go to https://supabase.com
2. Click "Start your project" 
3. Sign up with GitHub/Google
4. Click "New Project"

### Step 2: Create Database
1. **Project Name:** `car-rental-website`
2. **Database Password:** Choose a strong password
3. **Region:** Choose closest to you
4. **Pricing Plan:** Free (0$)
5. Click "Create new project"

⏳ **Wait 2-3 minutes** for setup completion

### Step 3: Setup Database Tables
1. In Supabase dashboard → Click **"SQL Editor"**
2. Click **"New query"**
3. Copy content from `supabase-setup.sql` file
4. Paste and click **"Run"** (or Ctrl+Enter)

### Step 4: Get API Keys
1. Go to **"Settings"** → **"API"**
2. Copy these values:
   - **Project URL:** `https://xxxxx.supabase.co`
   - **Project API Key:** `eyJhbGci...` (anon public)

### Step 5: Update Environment File
1. Open `.env.local` file in your project
2. Replace these lines:
```env
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

### Step 6: Restart Development Server
```bash
# Stop current server (Ctrl+C)
npm run dev
```

## ✅ Success Indicators

After setup, you should see:
- 🟢 **"Database Connected"** status (bottom-right corner)
- Data persists after page refresh
- Console shows "✅ Data loaded from Supabase successfully"

## 🔧 Troubleshooting

### Still seeing "Using Local Storage"?
1. Check `.env.local` file exists and has correct values
2. Restart development server
3. Check browser console for errors

### Database connection errors?
1. Verify API keys are correct
2. Ensure Supabase project is running
3. Check network connection

## 📧 Need Help?
If you encounter any issues:
1. Check the browser console (F12)
2. Verify all steps above
3. Restart the development server

---
**Note:** Without Supabase setup, your app will continue working with localStorage, but data will be lost on refresh.
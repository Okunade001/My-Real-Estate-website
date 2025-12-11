# 🔴 URGENT: Set Up Email to Receive Form Submissions

## The Problem
Your `.env.local` file has a placeholder password. You need to add your real Gmail App Password to receive emails.

## Quick Fix (5 minutes)

### Step 1: Get Your Gmail App Password

1. **Enable 2-Step Verification** (if not already enabled):
   - Go to: https://myaccount.google.com/security
   - Click "2-Step Verification" and follow the steps

2. **Generate App Password**:
   - Go to: https://myaccount.google.com/apppasswords
   - Select "Mail" as the app
   - Select "Other (Custom name)"
   - Type: "PremierEstate"
   - Click "Generate"
   - **Copy the 16-character password** (looks like: `abcd efgh ijkl mnop`)

### Step 2: Update .env.local File

1. Open the `.env.local` file in your project
2. Replace `your-app-password-here` with your actual App Password
3. Remove any spaces from the password (or keep them, both work)

**Example:**
```env
SMTP_PASS=abcdefghijklmnop
```

### Step 3: Restart Your Server

**IMPORTANT:** You MUST restart your server after updating `.env.local`

1. Stop your current server (press `Ctrl+C` in the terminal)
2. Start it again: `npm run dev`

### Step 4: Test It

1. Fill out the contact form at: http://localhost:3000/contact
2. Check your terminal - you should see: `✅ Email sent successfully!`
3. Check your email: emmanueladefarati98@gmail.com

## Troubleshooting

### Still not receiving emails?

1. **Check your terminal/console** - Look for error messages
2. **Check spam folder** - Emails might go to spam initially
3. **Verify the password** - Make sure you copied the App Password correctly
4. **Restart server** - Did you restart after updating .env.local?

### Common Errors:

- **"Invalid login"** → Wrong password or not using App Password
- **"Less secure app"** → You need to use App Password, not regular password
- **"Connection timeout"** → Check your internet connection

## What Happens Now?

✅ Contact form submissions → Email to emmanueladefarati98@gmail.com  
✅ Consultation requests → Email to emmanueladefarati98@gmail.com  
✅ All emails sent from: emmanueladefarati98@gmail.com

## Need Help?

Check the terminal output when you submit a form - it will show exactly what's happening!


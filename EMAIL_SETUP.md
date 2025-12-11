# Email Setup Guide

## Quick Setup

To receive emails from the contact and consultation forms, you only need to set up your Gmail App Password.

### Step 1: Enable 2-Step Verification
1. Go to your Google Account: https://myaccount.google.com/
2. Click on **Security**
3. Under "Signing in to Google", enable **2-Step Verification**

### Step 2: Generate App Password
1. Go to: https://myaccount.google.com/apppasswords
2. Select **Mail** as the app
3. Select **Other (Custom name)** as the device
4. Enter "PremierEstate Website" as the name
5. Click **Generate**
6. Copy the 16-character password (it will look like: `abcd efgh ijkl mnop`)

### Step 3: Create .env.local File
Create a file named `.env.local` in your project root with:

```env
SMTP_PASS=your-16-character-app-password
```

**That's it!** All other settings are already configured:
- SMTP_HOST: smtp.gmail.com
- SMTP_PORT: 587
- SMTP_USER: emmanueladefarati98@gmail.com
- CONTACT_FROM: PremierEstate Website <emmanueladefarati98@gmail.com>
- RECIPIENT: emmanueladefarati98@gmail.com

### Step 4: Restart Your Server
After creating `.env.local`, restart your development server:
```bash
# Stop the server (Ctrl+C)
npm run dev
```

## Testing

1. Fill out the contact form at: http://localhost:3000/contact
2. Fill out the consultation form at: http://localhost:3000/consultation
3. Check your email: emmanueladefarati98@gmail.com

## Troubleshooting

- **Not receiving emails?**
  - Check your terminal/console for error messages
  - Make sure you're using the App Password (not your regular Gmail password)
  - Verify 2-Step Verification is enabled
  - Check your spam folder

- **Getting errors?**
  - Make sure `.env.local` is in the project root (same folder as `package.json`)
  - Restart the server after creating/updating `.env.local`
  - Check that the App Password is correct (no spaces, all 16 characters)

## Important Notes

- The App Password is different from your regular Gmail password
- Never commit `.env.local` to git (it's already in .gitignore)
- Emails are sent from and to: emmanueladefarati98@gmail.com


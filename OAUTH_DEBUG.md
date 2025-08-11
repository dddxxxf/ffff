# Google OAuth Setup Instructions

## Quick Setup for Replit

1. **Get your Replit URL**: Copy the full URL from your browser address bar
2. **Go to Google Cloud Console**: https://console.cloud.google.com
3. **Navigate to**: APIs & Services → Credentials
4. **Click your OAuth 2.0 Client ID**
5. **Add this redirect URI**:
   ```
   https://[YOUR-REPLIT-URL]/api/auth/google/callback
   ```

## Important Notes:
- Must use `https://` (not http://)
- Must match exact subdomain from browser
- Must end with `/api/auth/google/callback`
- Save and wait 2-3 minutes for changes

## Example Setup:
Browser URL: `https://cryptouno-abc123.username.replit.app`
Add to Google: `https://cryptouno-abc123.username.replit.app/api/auth/google/callback`

## Status:
- ✅ Google OAuth client credentials configured
- ✅ Backend OAuth handling implemented  
- ✅ Frontend Google login buttons active
- ⚠️ Waiting for redirect URI to be added to Google Cloud Console

Once the redirect URI is added, Google login will work seamlessly alongside email verification.
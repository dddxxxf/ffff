# Google OAuth Setup for Privy

## Issue
Google authentication is currently disabled because it requires configuration in the Privy dashboard that we don't have access to.

## To Enable Google OAuth:

### 1. Access Privy Dashboard
- Go to https://dashboard.privy.io
- Log in with the account that owns App ID: `cme2wwna9011ejy0bdd5go3wk`

### 2. Configure Google OAuth
1. Navigate to **Login Methods** → **Socials** tab
2. Toggle **Google OAuth** to enable
3. Choose one option:
   - **Quick start**: Use Privy's default credentials (for testing)
   - **Production**: Configure your own Google Cloud Console credentials

### 3. For Production Setup (Recommended)
1. **Google Cloud Console**:
   - Create OAuth 2.0 Client ID
   - Add redirect URI: `https://auth.privy.io/oauth/callback`
   - Get Client ID and Secret

2. **Privy Dashboard**:
   - Enter your Google OAuth Client ID
   - Enter your Google OAuth Client Secret
   - Save configuration

### 4. Enable in Code
Once configured in Privy dashboard, change this line in `client/src/App.tsx`:
```typescript
loginMethods: ['email', 'wallet'], // Current
loginMethods: ['email', 'google', 'wallet'], // After setup
```

## Current Working Authentication
- ✅ **Email**: Email verification with one-time codes
- ✅ **Crypto Wallets**: MetaMask, WalletConnect, etc.
- ✅ **Embedded Wallets**: Auto-created for users without wallets

## Note
The current setup is production-ready even without Google OAuth. Users can authenticate via email or crypto wallets, which covers most use cases for a crypto gambling platform.
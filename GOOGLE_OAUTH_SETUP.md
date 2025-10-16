# Google OAuth Setup Guide

This guide explains how to set up Google OAuth authentication for the Security System application.

## Prerequisites

- A Google account
- Access to Google Cloud Console
- Django application with django-allauth installed

## Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click on the project dropdown at the top of the page
3. Click "New Project"
4. Enter a project name (e.g., "Security System OAuth")
5. Click "Create"

## Step 2: Configure OAuth Consent Screen

1. In the Google Cloud Console, navigate to "APIs & Services" > "OAuth consent screen"
2. Select "External" as the user type and click "Create"
3. Fill in the required information:
   - **App name**: Security System
   - **User support email**: Your email address
   - **Developer contact information**: Your email address
4. Click "Save and Continue"
5. On the "Scopes" page, click "Add or Remove Scopes"
6. Add the following scopes:
   - `userinfo.email`
   - `userinfo.profile`
   - `openid`
7. Click "Update" and then "Save and Continue"
8. On the "Test users" page (if using External testing), add your email address
9. Click "Save and Continue" and then "Back to Dashboard"

## Step 3: Create OAuth 2.0 Credentials

1. Navigate to "APIs & Services" > "Credentials"
2. Click "Create Credentials" > "OAuth client ID"
3. Select "Web application" as the application type
4. Configure the settings:
   - **Name**: Security System Web Client
   - **Authorized JavaScript origins**: 
     - `http://localhost:8000`
     - `http://127.0.0.1:8000`
   - **Authorized redirect URIs**:
     - `http://localhost:8000/accounts/google/login/callback/`
     - `http://127.0.0.1:8000/accounts/google/login/callback/`
5. Click "Create"
6. Copy the **Client ID** and **Client Secret** that appear

## Step 4: Configure Environment Variables

1. Open your `.env` file in the project root
2. The following variables should already exist:
   ```env
   GOOGLE_OAUTH2_CLIENT_ID=your-client-id-here
   GOOGLE_OAUTH2_CLIENT_SECRET=your-client-secret-here
   ```
3. Replace the values with your actual credentials from Step 3

## Step 5: Install Required Packages

Run the following command to install django-allauth:
```bash
pip install -r requirements.txt
```

## Step 6: Run Migrations

Run migrations to create the necessary database tables:
```bash
python manage.py migrate
```

## Step 7: Configure Django Admin

1. Run the development server:
   ```bash
   python manage.py runserver
   ```

2. Go to [http://localhost:8000/admin/](http://localhost:8000/admin/)

3. Log in with your superuser credentials

4. Navigate to "Sites" and click on "example.com"

5. Change the domain to `localhost:8000` and display name to "Security System"

6. Click "Save"

7. Navigate to "Social applications" under "Social accounts"

8. Click "Add social application"

9. Configure the following:
   - **Provider**: Google
   - **Name**: Google OAuth
   - **Client id**: Paste your Google Client ID
   - **Secret key**: Paste your Google Client Secret
   - **Sites**: Move "Security System" from "Available sites" to "Chosen sites"

10. Click "Save"

## Step 8: Test Google OAuth

1. Navigate to [http://localhost:8000/auth/login/](http://localhost:8000/auth/login/)
2. Click the "Continue with Google" button
3. You should be redirected to Google's login page
4. After logging in with Google, you'll be redirected back to your application
5. Your account will be created automatically using your Google credentials

## Troubleshooting

### Error: "redirect_uri_mismatch"
- Make sure the redirect URI in your Google Cloud Console exactly matches:
  - `http://localhost:8000/accounts/google/login/callback/`
- The trailing slash is important!

### Error: "Invalid client"
- Verify that your Client ID and Secret are correctly set in the `.env` file
- Check that the Social application in Django admin has the correct credentials

### Users can't login
- Ensure the Google OAuth consent screen is configured correctly
- If using "External" testing mode, make sure test users are added
- Check that the Site domain in Django admin is set to `localhost:8000`

### Error: "SITE_ID not found"
- Make sure `SITE_ID = 1` is set in [`settings.py`](security_system/settings.py:239)
- Run migrations: `python manage.py migrate`

## Features

### What Happens When Users Login with Google

1. **New Users**: 
   - A new user account is automatically created
   - Username is derived from their Google email
   - Email is verified automatically
   - An OTP secret is generated for 2FA setup

2. **Existing Users**:
   - If a user with the same email exists, they'll be linked to that account
   - They can use both traditional login and Google OAuth

3. **Security**:
   - Google handles password management
   - Users still have the option to enable 2FA for additional security
   - Account lockout protection still applies

## Production Configuration

When deploying to production:

1. Update the OAuth consent screen to "Production" status
2. Add your production domain to:
   - Google Cloud Console authorized origins and redirect URIs
   - Django `ALLOWED_HOSTS` in [`settings.py`](security_system/settings.py:25)
   - Django admin Sites configuration
3. Use HTTPS for all redirect URIs
4. Keep your Client Secret secure and never commit it to version control
5. Update the `.env` file with production credentials

## Additional Resources

- [Google OAuth 2.0 Documentation](https://developers.google.com/identity/protocols/oauth2)
- [django-allauth Documentation](https://django-allauth.readthedocs.io/)
- [Google Cloud Console](https://console.cloud.google.com/)
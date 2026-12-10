# Anobyt Machine Token Service – Final Authentication Requirements

We have finalized the authentication methods for the Anobyt Machine Token Service.

IMPORTANT: Do not implement additional authentication providers or methods at this stage. Implement exactly the following four login methods.

## 1. Authentication Methods

### Method 1: Email + Password

Signup:
- User enters name, email, password and confirm password.
- Validate email format and password strength.
- Check email uniqueness.
- Generate a six-digit email OTP.
- Send OTP to the user's email.
- User verifies OTP.
- Only after successful verification, create the active user account.
- Store password using Argon2id or BCrypt.
- Mark email as verified.

Login:
- User enters email on the first screen.
- On the next screen, user chooses Continue with Password.
- Display password field.
- Verify password securely.
- Authenticate user and issue tokens.

### Method 2: Email OTP Login

- User enters email.
- Selects Login with Email OTP.
- Generate a six-digit OTP.
- Send OTP to registered email.
- User enters OTP.
- Validate OTP, expiry and purpose.
- Authenticate the user.
- Issue access and refresh tokens.

OTP login must work even if the user has never configured a password, provided their email identity is verified.

### Forgot Password / Set Password

On the email login screen, provide a Forgot Password option.

Flow:
1. User enters registered email.
2. Generate a password-reset-specific OTP.
3. Send OTP to email.
4. User verifies OTP.
5. Display new password and confirm password fields.
6. Validate password strength.
7. Update password securely.
8. Invalidate existing refresh-token sessions.
9. Notify user that their password was changed.

A user who registered using Google or GitHub must also be able to set a password through a verified email-based password setup flow, provided ownership of the email has been established.

### Method 3: Google Sign-In

Implement Google authentication using OAuth 2.0 and OpenID Connect.

Requirements:
- Google login button.
- Validate OAuth state and OIDC identity tokens.
- Validate issuer, audience and signature.
- Retrieve verified email and provider subject ID.
- If the user is new, create an account.
- If the user already exists with a linked Google identity, authenticate them.
- Store provider identity separately in auth_identities.

### Method 4: GitHub Sign-In

Implement GitHub OAuth authentication.

Requirements:
- GitHub login button.
- Validate OAuth state.
- Obtain authenticated GitHub user identity.
- Obtain a verified email through the appropriate GitHub API flow.
- Use the GitHub provider user ID as the stable identity.
- Create an account for new users.
- Authenticate existing linked users.

Do not automatically link social accounts solely because their email addresses match. Require verified ownership and an explicit linking flow.

aisleepwebapp

## Email Setup for Password Reset

Currently, the password reset system is set up but **does not send real emails**. The reset links are logged to the console for testing.

### To Enable Real Email Sending:

#### Option 1: Using Supabase Edge Functions (Recommended)
1. Deploy the edge function: `supabase functions deploy send-password-reset-email`
2. Set up environment variables in Supabase dashboard:
   - `SENDGRID_API_KEY` or `RESEND_API_KEY`
3. Uncomment the email sending code in `src/lib/supabase.ts`

#### Option 2: Using EmailJS (Frontend only)
1. Create account at [EmailJS](https://www.emailjs.com/)
2. Set up email template
3. Add your credentials to `src/lib/emailService.ts`
4. Uncomment EmailJS code

#### Option 3: Using SendGrid directly
1. Get SendGrid API key
2. Set up backend endpoint
3. Configure CORS and authentication

### Current Status:
- ✅ Password reset UI complete
- ✅ Database schema ready
- ✅ Token generation and validation
- ❌ Real email sending (development mode only)

### Testing:
1. Click "Forgot Password?" on login page
2. Enter email address
3. Check browser console for reset link
4. Use the link to reset password
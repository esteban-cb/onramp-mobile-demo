# Coinbase Onramp + Twilio SMS Verification Demo

A React Native (Expo) demo app showing how to integrate **Coinbase Onramp** with **Twilio Verify** for SMS-based phone verification. This is required for Apple Pay checkout flows.

## Why Phone Verification?

Coinbase Onramp requires phone verification for Apple Pay transactions. From the [Apple Pay Onramp API docs](https://docs.cdp.coinbase.com/onramp-&-offramp/onramp-apis/apple-pay-onramp-api#user-verification):

> The developer is responsible for collecting and verifying the user's phone number before creating an Apple Pay order.

This demo shows a complete implementation using Twilio Verify for SMS OTP.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   React Native  │────▶│  Express Server │────▶│  Twilio Verify  │
│   (Frontend)    │     │   (Backend)     │     │     (SMS)       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                      │
         │                      ▼
         │              ┌─────────────────┐
         └─────────────▶│ Coinbase Onramp │
                        │   (Apple Pay)   │
                        └─────────────────┘
```

## Flow

1. User enters phone number in E.164 format (`+14155552671`)
2. App calls `/auth/sms/start` → Server sends SMS via Twilio
3. User receives 6-digit code
4. User enters code → App calls `/auth/sms/verify` → Twilio validates
5. If valid → Phone + timestamp stored → Proceed to Apple Pay checkout
6. Phone passed to Coinbase Onramp API with `phoneNumberVerifiedAt` timestamp

## Quick Start

### Prerequisites

- Node.js 18+
- Expo CLI (`npm install -g expo-cli`)
- [Coinbase Developer Platform](https://portal.cdp.coinbase.com) account
- [Twilio](https://twilio.com) account

### 1. Clone and Install

```bash
git clone https://github.com/esteban-cb/onramp-mobile-demo.git
cd onramp-mobile-demo

# Install app dependencies
npm install

# Install server dependencies
cd server && npm install && cd ..
```

### 2. Set Up Twilio

1. Create a Twilio account at [twilio.com](https://twilio.com)
2. Go to [Verify Services](https://console.twilio.com/us1/develop/verify/services)
3. Click **Create new Service**
4. Name it (e.g., "Onramp Demo")
5. Copy your credentials:
   - Account SID (from dashboard)
   - Auth Token (from dashboard)
   - Verify Service SID (from the service you just created)

### 3. Set Up Coinbase Developer Platform

1. Go to [CDP Portal](https://portal.cdp.coinbase.com/projects)
2. Create or select a project
3. Generate API keys
4. Copy your `API Key ID` and `API Key Secret`

### 4. Configure Environment

```bash
cd server
cp .env.example .env
```

Edit `server/.env`:

```env
PORT=3000

# CDP Credentials
CDP_API_KEY_ID=your-cdp-api-key-id
CDP_API_KEY_SECRET=your-cdp-api-key-secret

# Twilio Credentials
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_VERIFY_SERVICE_SID=VAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 5. Run the App

```bash
# Terminal 1: Start server
cd server && npm run dev

# Terminal 2: Start Expo app
npx expo start
```

## Key Files

### Backend (Express)

**`server/src/index.ts`** - Twilio SMS endpoints:

```typescript
import twilio from 'twilio';

const twilioClient = twilio(
  process.env.TWILIO_ACCOUNT_SID!,
  process.env.TWILIO_AUTH_TOKEN!
);

// Send verification code
app.post('/auth/sms/start', async (req, res) => {
  const { phone } = req.body;
  const r = await twilioClient.verify.v2
    .services(process.env.TWILIO_VERIFY_SERVICE_SID!)
    .verifications.create({ to: phone, channel: 'sms' });
  return res.json({ status: r.status }); // "pending"
});

// Verify code
app.post('/auth/sms/verify', async (req, res) => {
  const { phone, code } = req.body;
  const r = await twilioClient.verify.v2
    .services(process.env.TWILIO_VERIFY_SERVICE_SID!)
    .verificationChecks.create({ to: phone, code });
  return res.json({ status: r.status, valid: r.valid }); // "approved", true
});
```

### Frontend (React Native)

**`components/onramp/PhoneVerifyModal.tsx`** - Phone verification UI:

```typescript
// Send SMS
const startSms = async () => {
  await fetch(`${BASE_URL}/auth/sms/start`, {
    method: 'POST',
    headers: {'Content-Type':'application/json'},
    body: JSON.stringify({ phone })
  });
  setStep('code');
};

// Verify code
const verifySms = async () => {
  const r = await fetch(`${BASE_URL}/auth/sms/verify`, {
    method: 'POST',
    headers: {'Content-Type':'application/json'},
    body: JSON.stringify({ phone, code })
  }).then(res => res.json());

  if (r.status === 'approved' && r.valid) {
    await setVerifiedPhone(phone);  // Store for Onramp API
    onVerified(phone);
  }
};
```

**`hooks/useOnramp.ts`** - Passing phone to Coinbase:

```typescript
const result = await createApplePayOrder({
  // ... other params
  phoneNumber: phone,
  phoneNumberVerifiedAt: new Date(phoneAt).toISOString(),
  // ...
});
```

## Integration with Coinbase Onramp

After phone verification, the verified phone and timestamp are passed to the Coinbase Onramp API:

```typescript
{
  "phoneNumber": "+14155552671",
  "phoneNumberVerifiedAt": "2025-01-07T12:00:00.000Z",
  // ... other order params
}
```

This satisfies Coinbase's requirement for Apple Pay checkout.

## Twilio Pricing

- Twilio Verify: ~$0.05 per verification
- See [Twilio Verify Pricing](https://www.twilio.com/en-us/verify/pricing)

## Resources

- [Coinbase Onramp Docs](https://docs.cdp.coinbase.com/onramp-&-offramp/onramp-apis/onramp-overview)
- [Apple Pay Onramp API](https://docs.cdp.coinbase.com/onramp-&-offramp/onramp-apis/apple-pay-onramp-api)
- [Twilio Verify Docs](https://www.twilio.com/docs/verify)
- [Expo Documentation](https://docs.expo.dev/)

## License

MIT

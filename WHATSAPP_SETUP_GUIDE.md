# 📱 WhatsApp Integration Setup Guide

## ✅ Phase 2 Complete: WhatsApp Integration

**Status**: ✅ **IMPLEMENTATION COMPLETE**

---

## 📋 What Was Implemented

### 1. ✅ WhatsApp Service (`src/services/whatsappService.ts`)

Complete WhatsApp Cloud API integration:

- **Send text messages** via WhatsApp
- **Send interactive buttons** (up to 3 buttons per message)
- **Parse webhook payloads** from WhatsApp
- **Webhook verification** for WhatsApp setup
- **Format Trade Coach responses** for WhatsApp
- **Mock mode** for development/testing

**Features**:
- Phone number formatting (E.164 format)
- Error handling and logging
- Development-friendly mock mode

---

### 2. ✅ Webhook Handler (`server/server.js`)

Server-side webhook endpoints:

- **GET `/webhook/whatsapp`** - Webhook verification (required by WhatsApp)
- **POST `/webhook/whatsapp`** - Receive incoming messages
- **User lookup/creation** by phone number
- **Trade Coach integration** - Routes messages to Trade Coach
- **Response formatting** - Sends formatted responses back

**Flow**:
```
WhatsApp Message → Webhook → User Lookup → Trade Coach → Response → WhatsApp
```

---

## 🔧 Setup Instructions

### Step 1: WhatsApp Cloud API Setup

1. **Create Meta Business Account**
   - Go to https://business.facebook.com
   - Create or select a business account

2. **Set Up WhatsApp Business Account**
   - Navigate to Meta Business Suite
   - Go to WhatsApp → API Setup
   - Follow the setup wizard

3. **Get Your Credentials**
   - **Phone Number ID**: Found in WhatsApp → API Setup
   - **Access Token**: Generate in Meta App Dashboard
   - **Verify Token**: Create a custom token (e.g., `nextrade_whatsapp_verify_token`)

4. **Configure Webhook**
   - Webhook URL: `https://your-domain.com/webhook/whatsapp`
   - Verify Token: Use the same token you set in environment variables
   - Subscribe to: `messages` events

---

### Step 2: Environment Configuration

#### Server Environment (`server/env.local`)

```env
# WhatsApp Cloud API Configuration
WHATSAPP_PHONE_NUMBER_ID=123456789012345
WHATSAPP_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
WHATSAPP_VERIFY_TOKEN=nextrade_whatsapp_verify_token
WHATSAPP_API_VERSION=v21.0
```

#### Frontend Environment (`.env`)

```env
# WhatsApp Configuration (optional - for client-side)
VITE_WHATSAPP_PHONE_NUMBER_ID=123456789012345
VITE_WHATSAPP_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
VITE_WHATSAPP_API_VERSION=v21.0
```

---

### Step 3: Database Schema Update

Add `phone_number` column to `profiles` table:

```sql
-- Add phone_number column to profiles table
ALTER TABLE public.profiles
ADD COLUMN IF NOT EXISTS phone_number TEXT;

-- Create index for faster lookups
CREATE INDEX IF NOT EXISTS idx_profiles_phone_number 
ON public.profiles(phone_number);

-- Optional: Add unique constraint (if you want one phone per user)
-- ALTER TABLE public.profiles
-- ADD CONSTRAINT unique_phone_number UNIQUE (phone_number);
```

**Run this migration**:
```bash
# Using Supabase SQL Editor or psql
psql -h your-db-host -U postgres -d postgres -f add_phone_number_to_profiles.sql
```

---

### Step 4: Start the Server

```bash
cd server
npm install  # If not already installed
npm run dev  # or node server.js
```

The server will start on port 3001 (or PORT from env).

---

### Step 5: Configure Webhook in Meta Dashboard

1. Go to **Meta App Dashboard** → **WhatsApp** → **Configuration**
2. Click **Edit** on Webhook
3. Enter:
   - **Callback URL**: `https://your-domain.com/webhook/whatsapp`
   - **Verify Token**: `nextrade_whatsapp_verify_token` (or your custom token)
4. Click **Verify and Save**
5. Subscribe to **messages** field

---

## 🧪 Testing

### Test Webhook Verification

```bash
# Test webhook verification (GET)
curl "http://localhost:3001/webhook/whatsapp?hub.mode=subscribe&hub.verify_token=nextrade_whatsapp_verify_token&hub.challenge=test_challenge"
```

**Expected Response**: `test_challenge`

### Test Message Sending (Mock Mode)

If WhatsApp credentials are not configured, the service will use mock mode:

```typescript
import { WhatsAppService } from '@/services/whatsappService';

// Send a test message
const result = await WhatsAppService.sendMessage(
  '+1234567890',
  'Hello from NexTrade!'
);

console.log(result); // { success: true, messageId: 'mock_...' }
```

### Test with Real WhatsApp

1. **Send a message** to your WhatsApp Business number
2. **Check server logs** for incoming message
3. **Verify response** is sent back

---

## 📊 Message Flow

### Incoming Message Flow

```
1. User sends WhatsApp message
   ↓
2. WhatsApp Cloud API → POST /webhook/whatsapp
   ↓
3. Server parses webhook payload
   ↓
4. Lookup/create user by phone number
   ↓
5. Route to TradeCoachService.processTradeRequest()
   ↓
6. Trade Coach processes (AI + Market Data)
   ↓
7. Format response for WhatsApp
   ↓
8. Send response via WhatsAppService
   ↓
9. User receives response in WhatsApp
```

### Example Interaction

**User (WhatsApp)**: "What's the price of BTC?"

**System**:
1. Receives webhook
2. Looks up user by phone number
3. Processes through Trade Coach
4. Fetches BTC market data
5. Generates response with interactive buttons

**Response (WhatsApp)**:
```
📊 Market Data for BTC
Current Price: $50,234.56
Change: +2.45%
Trend: bullish (72% strength)
Risk Level: HIGH (65/100)

💡 Trade Suggestions:

1. BUY (82% confidence)
Strong bullish trend detected (72% strength). Market momentum is positive.
Current: $50234.56
Target: $52746.29
Stop Loss: $48727.52

[✅ Buy Now] [⏸️ Wait] [📊 More Analysis]
```

---

## 🔒 Security Considerations

### 1. Webhook Verification
- ✅ Verify token checked on GET request
- ✅ Only processes messages from verified webhook

### 2. Access Token Security
- ✅ Store tokens in environment variables (never commit)
- ✅ Use Supabase Vault for production secrets
- ✅ Rotate tokens regularly

### 3. User Privacy
- ✅ Phone numbers stored securely
- ✅ User lookup by phone number only
- ✅ No sensitive data in logs

### 4. Rate Limiting
- ⚠️ **TODO**: Add rate limiting to webhook endpoint
- ⚠️ **TODO**: Implement message throttling per user

---

## 🐛 Troubleshooting

### Webhook Verification Fails

**Problem**: Meta Dashboard shows "Webhook verification failed"

**Solutions**:
1. Check `WHATSAPP_VERIFY_TOKEN` matches in both places
2. Ensure server is accessible from internet (use ngrok for local testing)
3. Check server logs for verification requests

### Messages Not Received

**Problem**: Messages sent to WhatsApp number but not processed

**Solutions**:
1. Verify webhook is subscribed to `messages` field
2. Check server logs for incoming webhooks
3. Verify phone number ID is correct
4. Check access token hasn't expired

### User Lookup Fails

**Problem**: "Couldn't find your account" error

**Solutions**:
1. Ensure `phone_number` column exists in `profiles` table
2. Check phone number format (should be E.164: +1234567890)
3. Verify user creation logic in webhook handler

### Mock Mode Always Active

**Problem**: Service always uses mock mode even with credentials

**Solutions**:
1. Check environment variables are loaded correctly
2. Verify `WHATSAPP_PHONE_NUMBER_ID` and `WHATSAPP_ACCESS_TOKEN` are set
3. Restart server after setting environment variables

---

## 📝 API Reference

### WhatsAppService Methods

```typescript
// Send text message
await WhatsAppService.sendMessage(phoneNumber, message);

// Send interactive message with buttons
await WhatsAppService.sendInteractiveMessage(phoneNumber, text, buttons);

// Parse webhook payload
const parsed = WhatsAppService.parseWebhook(payload);

// Verify webhook (for GET request)
const challenge = WhatsAppService.verifyWebhook(mode, token, challenge, verifyToken);

// Format Trade Coach response
const formatted = WhatsAppService.formatTradeResponse(coachResponse);

// Check if configured
const isConfigured = WhatsAppService.isConfigured();
```

---

## 🚀 Next Steps

### Phase 3: Advanced Features

1. **Portfolio Tracking**
   - Store user positions
   - Track P&L
   - Performance metrics

2. **Real Trade Execution**
   - Broker API integration
   - Order management
   - Execution tracking

3. **Advanced Notifications**
   - Price alerts
   - Trade confirmations
   - Risk warnings

4. **Multi-Channel Support**
   - Telegram integration
   - SMS fallback
   - Email notifications

---

## 📚 Files Created/Modified

### New Files
- ✅ `src/services/whatsappService.ts` - WhatsApp API integration
- ✅ `WHATSAPP_SETUP_GUIDE.md` - This document

### Modified Files
- ✅ `server/server.js` - Added webhook handlers
- ✅ `server/env.example` - Added WhatsApp config

---

## ✅ Checklist

- [x] WhatsApp Service created
- [x] Webhook handlers implemented
- [x] User lookup by phone number
- [x] Trade Coach integration
- [x] Response formatting
- [x] Error handling
- [x] Mock mode for development
- [ ] Database migration (phone_number column)
- [ ] Production testing
- [ ] Rate limiting
- [ ] Security hardening

---

## 🎉 Success!

WhatsApp integration is complete and ready for testing. Follow the setup guide above to configure your WhatsApp Business API and start receiving trade coaching messages via WhatsApp!

**Next**: Test the integration with real WhatsApp messages, then proceed to Phase 3 for advanced features.


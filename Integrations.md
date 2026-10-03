## Razorpay

Payment Button IDs are centralized in `frontend/src/config/razorpay.js`. The README documents replacing test IDs with live IDs for production.

## OpenRouter

The AI assistant sends requests through `backend/api/ai-assistant.php`. The key remains server-side. The proxy also limits conversation/message/payload sizes and can enrich requests with student course and semester context.

## Telegram

Configure the bot token, username and webhook secret. Incoming webhook requests are validated against the shared secret.

## Socket.IO

The Node server supplies realtime chat, presence and live notification behavior.

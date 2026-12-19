TSR GAMER - TOKEN PAYMENT UPDATE

Rules:
- Regular users start with 0 tokens.
- Token price: INR 50 each.
- User can request 1 to 20 tokens.
- 1 token covers up to 4 bots in one guild launch.
- User submits UTR; request remains pending until admin approves.
- Admin uploads the payment QR from Admin Panel > TSR Token Payments.
- Approve adds the requested token count to the user's balance; reject does not add tokens.

Important:
- UTR verification is manual. The admin must check the payment in their UPI/bank app before approving.
- QR image is stored in assets/payment_qr.png or .jpg.
- Token requests are stored in token_orders.json.
- Existing non-admin users are migrated to 0 tokens once (token_system_v1 flag). This intentionally clears their old credit balance as requested.
- Keep a backup of users.json before deploying.
- Do not expose app.py or users.json publicly.

Run using the same command/environment used for the original project. Install requirements.txt first if needed.

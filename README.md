# MTM Training & Consultancy Mini App

A mobile-first, single-file Telegram Mini App frontend styled in the same simple layout as the supplied BuildConnect Ethiopia example.

## Files

- `index.html` — the complete responsive Mini App interface.
- `README.md` — setup and deployment notes.

## Features

- Home dashboard and service overview
- Practical accounting training, consultancy, and pre-audit service cards
- Service prices with 15% VAT breakdown
- Telegram-authenticated student registration
- Payment instructions sent to the student's Telegram chat by the existing Python bot
- Student account and payment-status view
- Contact information
- Admin command reference (actual administration remains inside the Telegram bot)

## Connect to the existing MTM bot

This frontend is designed to work with the Flask API routes already present in `bot.py`:

- `GET /api/services`
- `GET /api/me`
- `POST /api/register`

The page uses relative API paths, so serve `index.html` from the same Flask app/domain as the API. In the existing project, place this file at `frontend/dist/index.html` after creating the `frontend/dist` folder. The Flask `/` route in `bot.py` will then serve it.

The Mini App requires a valid Telegram `initData` value. Open it from the MTM Telegram bot; opening the page directly in a normal browser will not authenticate a student.

## Deploy

1. Keep the existing Python backend (`bot.py`, `requirements.txt`, and deployment configuration).
2. Create `frontend/dist/`.
3. Copy this `index.html` into `frontend/dist/index.html`.
4. Set the backend environment variables: `BOT_TOKEN`, `ADMIN_ID`, `WEBAPP_URL`, `TELEBIRR_NUMBER`, `ADMIN_PHONE`, and `DATABASE_PATH` (recommended for persistent storage).
5. Deploy the Flask app with persistent storage for the SQLite database.
6. Set the Telegram Mini App URL in BotFather and set `WEBAPP_URL` to the deployed HTTPS address.
7. Start the bot and open the Mini App from the Telegram bot.

## Important

- Do not put the Telegram bot token in this HTML file or commit it to GitHub.
- Keep `.env` and database files out of the public repository.
- The displayed service prices match the current values in the existing `bot.py`: training ETB 4,000 + ETB 600 VAT = ETB 4,600; consultancy and pre-audit ETB 6,000 + ETB 900 VAT = ETB 6,900.
- The registration form sends the phone number and selected service to the backend. The backend obtains the student's Telegram identity from Telegram's signed `initData`.
- Payment verification and student approvals remain handled by the Telegram bot's admin workflow.

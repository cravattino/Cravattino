# Cravattino website

Bilingual (English / Arabic) men's wear website with WhatsApp ordering, a uniform builder, wedding and corporate gift quotations sent to Telegram, a free WhatsApp new-arrivals list, and an admin panel.

Built with Next.js 16, React 19 and TypeScript. Data is stored in Supabase (database and file storage) in production, and in local files (`data/`) when you run it on your computer.

## Run it on your computer

```bash
npm install
npm run hash-password -- "a long password you will remember"
```

Copy the two lines it prints into a new file called `.env.local`, then:

```bash
npm run dev
```

Open http://localhost:3000 for the website and http://localhost:3000/admin for the admin panel.

The first time it runs, the site fills itself with sample products and looks marked "sample". Remove them from the admin dashboard once your real products are in.

## Environment variables

| Name | What it is |
| --- | --- |
| `SITE_URL` | Your public address, for example `https://www.cravattino.com` |
| `ADMIN_PASSWORD_HASH` | From `npm run hash-password` |
| `SESSION_SECRET` | From `npm run hash-password` |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key. Secret: never put it in front-end code or share it |
| `TELEGRAM_BOT_TOKEN` | From @BotFather |
| `TELEGRAM_CHAT_ID` | The chat that receives quotation requests |
| `TELEGRAM_WEBHOOK_SECRET` | Any long random text; protects the Accept button |
| `NEXT_PUBLIC_ANALYTICS_SRC` | Optional. Leave empty: no analytics run. If set, the script loads only after a visitor allows analytics |

## Set up Supabase (required before going live)

Hosting services like Render erase local files on every deploy, so production needs Supabase.

1. Create a project at supabase.com. Pick the region closest to Lebanon (for example Frankfurt).
2. Open SQL Editor, paste the contents of `supabase/schema.sql`, and run it. This creates the table and two storage buckets: `public-media` for product photos, and `private-uploads` for customer logos, which only the admin can open.
3. In Project Settings → API, copy the Project URL into `SUPABASE_URL` and the `service_role` key into `SUPABASE_SERVICE_ROLE_KEY`.

## Set up Telegram

1. In Telegram, message **@BotFather**, send `/newbot` and follow the steps. Copy the token into `TELEGRAM_BOT_TOKEN`.
2. Send any message to your new bot, then open `https://api.telegram.org/bot<TOKEN>/getUpdates` in a browser. The number after `"chat":{"id":` is your `TELEGRAM_CHAT_ID`. To use a group instead, add the bot to the group, send a message there, and use the group's id (it starts with `-`).
3. After the site is live, connect the Accept button. Run this once, replacing the three values:

```bash
curl "https://api.telegram.org/bot<TOKEN>/setWebhook" \
  -d "url=https://www.cravattino.com/api/telegram/webhook" \
  -d "secret_token=<TELEGRAM_WEBHOOK_SECRET>" \
  -d 'allowed_updates=["callback_query"]'
```

Each request arrives as the preview image (uniforms), a message with all details and the buttons **✅ Accept** and **💬 WhatsApp**, and the logo file. Telegram does not allow phone-call buttons, but the phone number in the message is tappable.

## Deploy on Render

1. Push this folder to your GitHub account.
2. In Render, create a **Web Service** from the repository.
3. Build command: `npm ci && npm run build`. Start command: `npm start`. Node version 20 or newer.
4. Add all the environment variables above.
5. Add your domain and make sure HTTPS is on.

## Launch checklist

The admin dashboard shows what is still missing. Before going live:

- Add your WhatsApp number and full business details in **Settings** (legal name, commercial register number, address, email, phone). The legal pages show a yellow "missing" marker until you do.
- Replace the sample products and looks with your own, and use your own photos.
- Check the size guide in `lib/i18n/en.ts` and `lib/i18n/ar.ts` (`sizeTable`) against your real sizes. The values included are typical sizes, not your measurements.
- Connect Supabase and Telegram.
- Have a Lebanese lawyer review the legal pages (see below).

## Security in this build

- Strict Content Security Policy with a fresh nonce per request; no third-party scripts, fonts, embeds or trackers.
- HSTS, frame blocking, no MIME sniffing, strict referrer and permissions policies.
- Admin: bcrypt-hashed password, signed session cookie (httpOnly, SameSite=Strict, Secure, 8 hours), login rate limit, admin pages not indexed, every admin action re-checks the session.
- Forms: server-side validation, same-origin check, per-IP and global rate limits, hidden spam trap, size limits.
- Uploads: file type checked from the file's content, not its name. Customer logos are stored privately and only the admin can open them.
- Supabase: row-level security on, no public access; only the server's secret key can read or write.
- Spreadsheet export protects against formula injection.
- Dependencies: `npm audit` reports 0 vulnerabilities at the time of build.

The rate limiter keeps counts in memory, which is enough for one server. If you later run several servers, move it to a shared store such as Upstash Redis.

## Legal notes (not legal advice)

The legal pages are written with Lebanese Law No. 81/2018 (electronic transactions and personal data) and Consumer Protection Law No. 659/2005 (Article 55, 10-day right to change your mind on distance sales) in mind. Points to confirm with a lawyer:

1. **Declaration to the Ministry of Economy and Trade.** Law 81/2018 generally requires a declaration to the Ministry before processing personal data, unless an exemption applies. Ask whether Cravattino needs to file one.
2. **Business identity.** Fill in your registered name, commercial register number and address. Selling online without identifying the seller is a risk.
3. **Data stored outside Lebanon.** Telegram, Supabase, Render and WhatsApp (Meta) keep data on foreign servers. The privacy policy says so; confirm this is acceptable for your situation.
4. **Returns policy choices.** The 10-day period comes from the law. Excluding custom logo items, the 7-day refund time, and the customer paying return delivery are business choices; check they are allowed.
5. **Promises in the text.** "We will contact you within 24 hours" (quotation confirmation) and "we answer within 30 days" (privacy requests) are commitments. Keep them or edit them in `lib/i18n` and `lib/legal.tsx`.
6. **Customer logos.** Customers confirm they own the logo they upload. Refuse orders for other brands' logos.
7. **WhatsApp messages.** Only message people who signed up, remove anyone who replies STOP, and follow WhatsApp's Business and Commerce policies.
8. **Prices in US dollars.** Check the Ministry of Economy's current rules on displaying prices.

## Content and copyright

No stock photos, reviews, testimonials, ratings or "trusted by" logos are included. All product drawings are original SVG made for this site. Fonts (Bodoni Moda, Jost, IBM Plex Sans Arabic, Noto Naskh Arabic) are under the SIL Open Font License and served from your own server. Only upload photos you took or have written permission to use.

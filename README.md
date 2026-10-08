# Invescredi website

This is a Vercel-ready website with same-origin API functions for OTP verification, lead capture, and RBI-rate updates.

## Publish with GitHub and Vercel

1. Create a new empty GitHub repository.
2. Upload the contents of this folder to that repository (make sure `index.html` is in the repository root).
3. In Vercel, choose **Add New → Project**, import the GitHub repository, and click **Deploy**. Use the **Other** framework preset and leave the build command blank.
4. In the Vercel project’s **Settings → Environment Variables**, add every required value listed in `.env.example` as a **Secret** for Production (and separately for Preview if wanted).
5. Redeploy. Vercel will give you a public `*.vercel.app` address. Future GitHub pushes will automatically create deployments.

## What is live now

All information pages, calculators, form validation, OTP verification, and lead capture are included. The browser uses these same-site endpoints:

| Endpoint | Purpose |
| --- | --- |
| `POST /api/otp/send` | Sends a six-digit OTP through MSG91. |
| `POST /api/otp/verify` | Verifies the OTP and creates a short-lived lead token. |
| `POST /api/lead` | Stores the verified lead in Redis and emails the owner. |
| `GET /api/rates` | Gets saved RBI rates. |
| `POST /api/admin/rates` | Updates rates using the `X-Admin-Key` header. |

## Before using this for real leads

Create an [Upstash Redis](https://upstash.com/) database and place its REST URL and token in Vercel as `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`. Add valid MSG91 and SMTP credentials too. The site is already configured to call `/api`, so do not expose any secret in `index.html`.

The supplied Python file remains in the original archive as a reference implementation. It uses in-memory OTPs and SQLite, neither of which is reliable on Vercel’s serverless filesystem, so it is deliberately not included in this deployment project.

The optional WhatsApp settings are not yet sent by the Vercel API. Add them only when that acknowledgement flow is implemented and approved in Meta.

## Local preview

Open `index.html` directly in a browser, or run this command from the folder:

```sh
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

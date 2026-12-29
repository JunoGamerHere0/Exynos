# ⚡ EXYNOS — WhatsApp Bot

A fast WhatsApp multi-device bot. Menu, downloaders, stickers, group
protection, AI, games and more.

## 1. Get a Session ID
Open the session site, pair your WhatsApp (QR or pair code **EXYNOS00**),
and copy your Session ID. It looks like `EXYNOS~ABCD1234`.
👉 https://exynos-session.up.railway.app

> ⚠️ Session ID is like a password. Never share it with anyone.
> Use a separate number if possible — unofficial bots can get banned.

## 2. Deploy (free)
**Render:** Fork this repo → Render → New Web Service → connect your fork →
Build `npm install`, Start `npm start` → add env vars below → Deploy.

**Railway:** New Project → Deploy from GitHub repo → add env vars → Deploy.

**Heroku:** New app → connect GitHub repo (container stack) → add env vars → Deploy.

## 3. Environment variables
| Name | Value |
|---|---|
| `SESSION_ID` | `EXYNOS~XXXXXXXX` (required) |
| `SESSION_URL` | `https://exynos-session.up.railway.app` |
| `BOT_INFO` | `Exynos;YourName;https://photo-url` (menu name, owner, photo) |
| `OWNER_NUMBER` | `919876543210` (with country code) |
| `PREFIX` | `.` — or `null` for no prefix, or any emoji like 🔥 |
| `MODE` | `public` or `private` |

## 4. Use
Send `.menu` in WhatsApp. Change prefix anytime with `.setprefix !`,
menu name/photo with `.setmenuinfo Name;Owner;PhotoURL`.

---
## தமிழில்
1. முதலில் session site-ல் pair பண்ணி Session ID எடுங்கள்.
2. இந்த repo-வை fork பண்ணி Render/Railway/Heroku-ல் deploy பண்ணுங்கள்.
3. `SESSION_ID` env var-ல் உங்கள் Session ID போடுங்கள்.
4. WhatsApp-ல் `.menu` அனுப்புங்கள். Session ID-ஐ யாருக்கும் கொடுக்காதீங்க!

<div align="center">

<img src="https://cosmo-uploader.onrender.com/dl/KLQny1Y_Bq76" alt="EXYNOS" width="420">

<h1> EXYNOS</h1>

<p><b>EXYNOS is a fast multi-device WhatsApp bot built with Node.js — 204 commands, top class.</b></p>

<p>
  <a href="https://exynos-session.up.railway.app"><img src="https://img.shields.io/badge/WEBSITE-000000?style=for-the-badge" alt="WEBSITE"></a>
  <a href="https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K"><img src="https://img.shields.io/badge/CHANNEL-000000?style=for-the-badge&logo=whatsapp&logoColor=white" alt="CHANNEL"></a>
  <a href="https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K"><img src="https://img.shields.io/badge/GROUP-000000?style=for-the-badge&logo=whatsapp&logoColor=white" alt="GROUP"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Commands-204-FF2A2A?style=for-the-badge" alt="204 commands">
  <img src="https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Deploy-Free-000000?style=for-the-badge" alt="Free deploy">
</p>

</div>

---

## Features

- **204 working commands** — group, download, media, tools, fun, AI, mail and more.
- **Quick pairing.** Link WhatsApp with QR or pair code **EXYNOS00** and get a short session ID (`EXYNOS~XXXXXXXX`). Session ID comes to your WhatsApp self chat.
- **Phoenix-style menu** with your photo, bot name, owner, prefix, platform, runtime.
- **Your prefix, your style.** Default `.` — change it to any symbol or emoji, or `null` for no prefix.
- **Deploy anywhere free.** Render, Railway, Heroku, Koyeb or your own VPS. No card needed for the session site.
- **Group protection.** Antilink, antidelete, antibadword, warn system, welcome/goodbye, anticall.
- **Downloaders & media.** Song, video, Instagram, TikTok, Facebook, sticker maker, view-once saver, TTS, translate.
- **Simple configuration.** A few environment variables control prefix, mode, menu name/photo and owner.

---

## Quick Start

| Step | Action |
|:---:|---|
| **1** | Open **[exynos-session.up.railway.app](https://exynos-session.up.railway.app)** and pair your WhatsApp (QR or pair code **EXYNOS00**) to get a session ID (`EXYNOS~XXXXXXXX`). |
| **2** | **Fork** this repository to your GitHub account. |
| **3** | **Deploy** it on a host below and add your variables. |
| **4** | Send `.menu` to your bot on WhatsApp. |

> [!IMPORTANT]
> Keep your session ID private — it works like a password. Never share it with anyone, and never run the same session in two places at once.

---

## Deployment

<p align="center">
  <a href="https://heroku.com/deploy?template=https://github.com/JunoGamerHere0/Exynos"><img src="https://www.herokucdn.com/deploy/button.svg" alt="Deploy to Heroku"></a>
  <a href="https://render.com/deploy?repo=https://github.com/JunoGamerHere0/Exynos"><img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render"></a>
  <a href="https://railway.app/new/template?template=https://github.com/JunoGamerHere0/Exynos"><img src="https://railway.app/button.svg" alt="Deploy on Railway"></a>
  <a href="https://app.koyeb.com/deploy?type=git&repository=https://github.com/JunoGamerHere0/Exynos&branch=main&name=exynos"><img src="https://www.koyeb.com/static/images/deploy/button.svg" alt="Deploy to Koyeb"></a>
</p>

<details>
<summary><b>Render</b> (recommended)</summary>
<br>

1. **New > Blueprint**, then pick your forked repo (Docker runtime).
2. Fill `SESSION_ID` and `OWNER_NUMBER`.
3. Deploy.

</details>

<details>
<summary><b>Railway</b></summary>
<br>

1. **New Project > Deploy from GitHub repo**, pick your fork.
2. Add `SESSION_ID` and `OWNER_NUMBER`, then deploy.

</details>

<details>
<summary><b>Heroku</b></summary>
<br>

1. Create the app and run `heroku stack:set container -a <app>`.
2. Add `SESSION_ID` and `OWNER_NUMBER`.
3. Deploy the repo and turn on the **worker** dyno.

</details>

<details>
<summary><b>Koyeb</b></summary>
<br>

1. **Create Service > GitHub**, pick your repo, builder **Dockerfile**.
2. Port `3000` (HTTP), health check path `/`.
3. Add `SESSION_ID` and `OWNER_NUMBER`, then deploy.

</details>

<details>
<summary><b>VPS</b></summary>
<br>

```bash
git clone https://github.com/JunoGamerHere0/Exynos.git
cd Exynos
npm install --omit=dev
SESSION_ID=EXYNOS~XXXXXXXX OWNER_NUMBER=919876543210 npm start
```

</details>

---

## Configuration

Set these as environment variables on your host.

| Variable | Required | Description |
|---|:---:|---|
| `SESSION_ID` | Yes | Your `EXYNOS~XXXXXXXX` session ID from the session site. |
| `OWNER_NUMBER` | Yes | Your number with country code, digits only (for example `919876543210`). |
| `PREFIX` / `HANDLER` | No | Command prefix. Default `.` — use `null` for no prefix, or any emoji like 🔥. `HANDLER` is an alias. |
| `BOT_INFO` | No | Menu info in the format `Name;Owner;PhotoURL`. Default name **Exynos**. |
| `MODE` / `WORK_TYPE` | No | `public` (everyone) or `private` (owner only). `WORK_TYPE` is an alias. |
| `RAILWAY_API` | No | Railway token (Account Settings > Tokens). Needed only for `.update` / `.setvar` owner commands on Railway. |
| `RENDER_API` | No | Render API key (Account Settings > API Keys). Needed only for `.update` / `.setvar` on Render. |
| `MONGODB_URI` | No | Optional MongoDB connection string. When set, bot settings are saved in MongoDB and survive redeploys. Not required to run the bot. |
| `DATABASE_URL` | No | Optional database URL. A `mongodb://` / `mongodb+srv://` value works like `MONGODB_URI`. Not required to run the bot. |
| `SESSION_URL` | No | Session site URL. Default `https://exynos-session.up.railway.app`. |

<details>
<summary><b>Example <code>.env</code></b></summary>
<br>

```env
SESSION_ID=EXYNOS~XXXXXXXX
OWNER_NUMBER=919876543210
PREFIX=.
BOT_INFO=Exynos;YourName;https://example.com/menu.jpg
MODE=public
```

</details>

Change things anytime from WhatsApp: `.setprefix !`, `.setmenuinfo Name;Owner;PhotoURL`, `.mode private`.

---

## Commands (204)

| Category | Count | Examples |
|---|:---:|---|
| Group | 34 | antilink, antidelete, tagall, hidetag, promote, kick, warn, welcome |
| Fun | 29 | quote, joke, truth, dare, ship, coin, dice |
| Converter | 18 | sticker, toimg, toaudio, tovideo |
| Media | 18 | vv, save, blur, grey, qr |
| Tools | 18 | calc, weather, define, shorten, base64 |
| Text | 15 | fancy, trt (translate), reverse |
| Settings | 15 | setprefix, setmenuinfo, mode, sudo, anticall, autostatus |
| Info | 13 | menu, alive, ping, runtime, platform, owner, support |
| Search | 12 | github, lyrics, image search |
| Owner | 8 | block, unblock, join, leave, restart |
| Download | 7 | song, video, insta, tiktok, fb, twitter, dl |
| Voice | 6 | tts and voice effects |
| Anime | 5 | waifu, neko, kitsune, husbando |
| Mail | 4 | tempmail, inbox, readmail, myemail |
| AI | 2 | ai, imagine |
| Games | 1 | ttt (tic-tac-toe) |

Send `.menu` in WhatsApp to see the full list.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| Bot does not reply | Check `SESSION_ID` is correct, prefix matches `PREFIX`, and `MODE` is not `private`. |
| Disconnected / logged out | Same session running in two places. Stop the extra deployment, pair again for a fresh session ID. |
| Invalid session | Re-copy the full ID including `EXYNOS~`, or generate a new one on the website. |
| Bot sleeps on free host | Free plans sleep when idle. Use a monitor like UptimeRobot or a VPS. |

Still stuck? Ask in the [WhatsApp group](https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K).

---

## Safety Notice

> [!WARNING]
> Unofficial WhatsApp bots can get a number banned, especially with bulk group add/remove. Use sparingly and prefer a secondary number for the bot.

This project is not affiliated with or endorsed by WhatsApp or Meta. Use it at your own risk.

---

## Community

> [!TIP]
> **Join EXYNOS to get updates, new features and help from other users.**
>
> - **Website / Session:** https://exynos-session.up.railway.app
> - **WhatsApp Channel:** https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K
> - **WhatsApp Group:** https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K

---

## Developer

<div align="center">

<h3>Juno Gamer</h3>
<p>Creator and maintainer of EXYNOS</p>

<p>
  <a href="https://github.com/JunoGamerHere0"><img src="https://img.shields.io/badge/GitHub-JunoGamerHere0-000000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://chat.whatsapp.com/BiPcubu77Ep3S7QTZheM0K"><img src="https://img.shields.io/badge/Follow-Channel-FF2A2A?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=000000" alt="Follow the channel"></a>
</p>

<p><i>If EXYNOS helps you, give the repo a star ⭐ It keeps the project going.</i></p>

</div>

---

## Credits

- [Baileys](https://github.com/WhiskeySockets/Baileys) — WhatsApp multi-device library
- Everyone who tests EXYNOS and reports issues in the group

---

<div align="center">

Powered by [Baileys](https://github.com/WhiskeySockets/Baileys) &nbsp;|&nbsp; Crafted by **Juno Gamer** &nbsp;|&nbsp; **EXYNOS** 


</div>

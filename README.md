# 👔 TRMNL — The Bro Code Plugin

A custom [TRMNL](https://usetrmnl.com/) Private Plugin that displays articles from **Barney Stinson's *The Bro Code*** (*How I Met Your Mother*), styled for e-ink displays across both **TRMNL OG** and **TRMNL X**.

---

## ✨ Features

- **Zero Backend Required:** Uses TRMNL's **Polling** strategy against a static JSON file (`data/bro_code.json`) with a prime-mixed Liquid timestamp hash (avoiding even-modulo cycling on fixed refresh intervals) and a built-in fallback.
- **Crisp Vector Art & Responsive Sizing:** Includes an inline SVG Suit & Tie emblem in `src/shared.liquid` that scales cleanly between **TRMNL OG** and **TRMNL X**—no external image requests or muddy e-ink dithering needed.
- **All 4 TRMNL Layouts Supported:**
  - `full.liquid` — Hero layout with responsive Suit & Tie badge, `data-clamp="5"`, and full article typography.
  - `half_horizontal.liquid` — Compact horizontal split with `data-clamp="3"`.
  - `half_vertical.liquid` — Centered vertical stack with `data-clamp="6"`.
  - `quadrant.liquid` — Space-efficient card with inline mini-icon and `data-clamp="4"`.
- **94 Canon Articles & Amendments:** Compiled from the show and *The Bro Code* in `data/bro_code.json`.

---

## 📁 Repository Structure

```text
trmnl-bro-code/
├── data/
│   └── bro_code.json             # Bro Code articles dataset
├── deploy/
│   └── .htaccess.example         # Hardened Apache/LiteSpeed config for static hosting
├── src/
│   ├── shared.liquid             # Prime-mixed Liquid logic, inline SVG emblem, and responsive CSS
│   ├── full.liquid               # Full screen layout
│   ├── half_horizontal.liquid    # Half Horizontal layout
│   ├── half_vertical.liquid      # Half Vertical layout
│   └── quadrant.liquid           # Quadrant layout
├── LICENSE
├── README.md
└── settings.yml                  # TRMNL Private Plugin / Recipe manifest
```

---

## 🚀 Setup Guide

### 1. Host `bro_code.json`
Upload `data/bro_code.json` to any HTTPS static host (e.g., a dedicated subdomain like `https://trmnl.example.com/bro_code.json`, GitHub Raw, or an S3/Cloudflare Pages bucket).

### 2. Create the Private Plugin in TRMNL
1. Go to **Plugins → Private Plugins → Create New** in your TRMNL dashboard.
2. Set **Name** to `The Bro Code`.
3. Configure **Polling**:
   - **Strategy:** `Polling`
   - **Polling URL(s):** `https://trmnl.example.com/bro_code.json`
   - **Polling Verb:** `GET`
   - **Nearest refresh rate:** `1 hour` or `1 day`
4. Click **Save** to open the Markup Editor.

### 3. Add the Liquid Templates
Copy the contents of each file in `src/` into the corresponding tab in the TRMNL Markup Editor:
- `src/shared.liquid` → **Shared** tab
- `src/full.liquid` → **Full** tab
- `src/half_horizontal.liquid` → **Half Horizontal** tab
- `src/half_vertical.liquid` → **Half Vertical** tab
- `src/quadrant.liquid` → **Quadrant** tab

Click **Force Refresh** and check **{ } Variables** to confirm `rules` loads cleanly.

---

## 🔒 Optional: Hardening Static Hosting (`.htaccess`)

If you host `bro_code.json` on an Apache or LiteSpeed shared host (such as Hostinger), `deploy/.htaccess.example` provides a hardened baseline:
- Disables directory browsing (`Options -Indexes`).
- Enforces access strictly through your dedicated subdomain.
- Blocks PHP/CGI/script execution and restricts HTTP methods to `GET`/`HEAD`.
- Restricts `.json` polling to TRMNL's published server IPs (`https://trmnl.com/api/ips`) plus your own IP for browser previews.
- Sets `Cache-Control: no-store` on `.json` responses.

---

## 💡 Get TRMNL

Thinking about getting a TRMNL e-ink device? Feel free to use my [TRMNL referral link](https://trmnl.com/?ref=OmarVallenilla) (disclosure: it's a Give $10, Get $10 referral—you get $10 off and I get $10 too).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

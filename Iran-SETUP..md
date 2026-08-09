# IRAN.md — AI Coding Roadmap: Iran Edition

&gt; راهنمای عملی برای توسعه‌دهندگان ایران: دور زدن تحریم، ابزارهای جایگزین، و مسیر درآمد.

---

## ⚠️ واقعیت تحریم (۲۰۲۶)

شرکت‌های آمریکایی (Anthropic, OpenAI, GitHub, Stripe, Railway, Render) به‌دلیل OFAC، IP و پرداخت ایران را مسدود می‌کنند.  
**راه‌حل:** VPN پایدار + کارت مجازی (برای Primary Stack) + Fallback Stack کاملاً رایگان.

---

## 🔧 Phase 0-Pre: Setup from Iran | ۳–۵ روز

قبل از شروع رودمپ، این‌ها را آماده کن:

- [ ] **VPN پایدار** (نه فیلترشکن رایگان ناپایدار). برای Cursor/Claude API لازم است.
- [ ] **VS Code + Continue.dev + Ollama** نصب شود (Fallback Stack — نیاز به VPN/پرداخت ندارد).
- [ ] **مدل‌های لوکال** دانلود شوند: `llama3.1:8b`، `qwen2.5:7b` (با Ollama).
- [ ] **GitHub Account** با VPN ساخته شود (احتمال مسدود شدن IP ایران).
- [ ] **(اختیاری)** کارت مجازی از صرافی معتبر برای API Key بین‌المللی (Claude/OpenAI/DeepSeek).

---

## 🤖 AI Tools: Primary vs Fallback

| ابزار اصلی | مشکل از ایران | Fallback | وضع Fallback |
|-----------|--------------|----------|-------------|
| **Cursor ($20)** | IP مسدود + کارت خارجی | **VS Code + Continue.dev + Ollama** | ✅ رایگان، لوکال، بدون VPN |
| **Claude Code ($20)** | IP مسدود + API Key | **Aider + Ollama** یا **DeepSeek API** | ✅ لوکال رایگان / API ارزان |
| **OpenAI API** | تحریم رسمی | **DeepSeek API** / **Kimi K2.5** | ✅ چینی، کم‌ریسک‌تر |
| **GitHub Copilot** | تحریم | **Codeium** (رایگان) | ✅ باز |

### توصیه عملی
- **روزمره:** Cursor با VPN (اگر داری) یا VS Code + Continue + Ollama.
- **تسک پیچیده:** Claude Code با VPN (Max plan) یا Aider + DeepSeek API.
- **اگر VPN قطع شد:** Ollama لوکال کار می‌کند. سرعت کمتر، ولی مسیر متوقف نمی‌شود.

---

## 🚀 Deploy: Primary vs Fallback

| ابزار اصلی | مشکل از ایران | Fallback | وضع Fallback |
|-----------|--------------|----------|-------------|
| **Railway / Render** | کارت خارجی | **Liara** (PaaS ایرانی) | ✅ ریالی، پشتیبانی فارسی |
| **Vercel** | IP ممکن است مسدود شود | **GitHub Pages / Cloudflare Pages** | ✅ رایگان، Static |
| **Fly.io** | کارت خارجی | **ParsPack VPS** (خارجی با پرداخت ریالی) | ✅ ریالی |
| **AWS/GCP** | تحریم | **ArvanCloud** / **Darkube** / **Fandogh** | ✅ ایرانی |

### توصیه عملی
- **Backend:** Liara (ساده‌ترین) یا ParsPack VPS (کنترل بیشتر).
- **Frontend Static:** GitHub Pages یا Cloudflare Pages.
- **CDN/Storage:** ArvanCloud.

---

## 💳 Payment: Primary vs Fallback

| ابزار اصلی | وضع از ایران | Fallback |
|-----------|-------------|----------|
| **Stripe** | ❌ غیرممکن | **ZarinPal / IDPay** (SaaS داخلی) |
| **PayPal** | ❌ غیرممکن | **USDT (Crypto)** / **واسط پول‌رسان** |

### مسیرهای درآمد واقع‌بینانه برای ایران

| مسیر | پلتفرم | ارز | ریسک |
|------|---------|------|------|
| **فریلنسری داخلی** | Quera, Ponisha, Parscoders | ریال | ✅ کم |
| **فریلنسری خارجی + واسط** | Upwork, Toptal → PayPal واسط | دلار | ⚠️ متوسط |
| **SaaS داخلی** | ZarinPal | ریال | ✅ کم |
| **فروش محصول دیجیتال** | بازارهای ایرانی | ریال | ✅ کم |
| **فریلنسری خارجی + کریپتو** | Direct clients → USDT | دلار | ⚠️ نوسان |

&gt; **نکته:** Stripe برای Seller ایرانی غیرممکن است. SaaS خودت را با ZarinPal بساز و داخل ایران بفروش، یا با USDT از Client خارجی بگیر.

---

## 📚 منابع ویژه ایران

- [Awesome Services for Iranian Developers](https://github.com/professormahi/awesome-services-4-iranian-developers) — لیست کامل سرویس‌های PaaS/IaaS/CDN ایرانی.
- **Ponisha** — بزرگ‌ترین پلتفرم فریلنسری ایران.
- **Parscoders** — فریلنسری تخصصی برنامه‌نویسی.
- **Liara** — PaaS ایرانی مشابه Heroku.
- **ArvanCloud** — زیرساخت ابری ایرانی.

---

## 🎯 چک‌لیست سریع
□ VPN پایدار فعال
□ VS Code + Continue.dev + Ollama نصب
□ Ollama pull llama3.1:8b
□ Ollama pull qwen2.5:7b
□ GitHub Account (با VPN)
□ (اختیاری) کارت مجازی برای Claude/OpenAI API
□ Liara Account ساخته شود
□ ZarinPal Merchant فعال (برای SaaS داخلی)



---

## 💡 نکات طلایی

1. **Primary Stack (Cursor/Claude) را حذف نکن** — با VPN و کارت مجازی کار می‌کند. Fallback برای روزهای قطعی است.
2. **Ollama را جدی بگیر** — مدل ۸B روی CPU لپ‌تاپ اجرا می‌شود. رایگان و بدون تحریم.
3. **DeepSeek API** ارزان‌تر و کم‌ریسک‌تر از OpenAI برای ایران است.
4. **درآمد ریالی را دست کم نگیر** — Ponisha/Quera پروژه‌های Python/Automation فراوان دارند.
5. **GitHub را با VPN مدیریت کن** — IP ایران ممکن است مسدود شود.

---

*این فایل مکمل `README.md` است. رودمپ اصلی تغییر نکرده؛ فقط اینجا Fallback و راهکارهای ایران‌پسند اضافه شده.*

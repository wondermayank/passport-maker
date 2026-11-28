<div align="center">

<img src="favicon.svg" alt="Wonder ID logo" width="96" height="96" />

# 🪪 Wonder ID

### Passport photos, made at home.

**A free passport, visa and form photo maker. AI background removal, auto face alignment, print sheets and a KB compressor for online forms.**
No sign-up, no watermark, and your photo never leaves your device.

<br />

[![Use It Now](https://img.shields.io/badge/🚀_USE_IT_NOW-passport.wondermayank.in-573AFC?style=for-the-badge)](https://passport.wondermayank.in/)
[![Free](https://img.shields.io/badge/100%25-FREE-2ea44f?style=for-the-badge)](https://passport.wondermayank.in/)
[![Private](https://img.shields.io/badge/PRIVATE-STAYS_ON_YOUR_DEVICE-0A84FF?style=for-the-badge)](#-privacy)

[![Website](https://img.shields.io/badge/🌐_WONDERMAYANK.IN-1f2937?style=for-the-badge)](https://wondermayank.in/)
[![Contact](https://img.shields.io/badge/✉️_CONTACT-1f2937?style=for-the-badge)](https://wondermayank.in/contact)
[![GitHub](https://img.shields.io/badge/GITHUB-wondermayank-181717?style=for-the-badge&logo=github)](https://github.com/wondermayank)

<br />

[![Tech](https://skillicons.dev/icons?i=html,css,js,cloudflare)](#-deploy)

<br />

⭐ **If this helps you, please star the repo!** ⭐

</div>

---

## 🧭 How it works

| Step | What happens |
| :-: | --- |
| 1️⃣ **Add a photo** | Upload a photo or take a selfie. Any phone selfie in daylight works. |
| 2️⃣ **AI fixes it** | New background, face sized and straightened, then checked against the rules. |
| 3️⃣ **Print or upload** | Get a print sheet for the photo shop, or a file for online forms. |

## ✨ Features

| | Feature | Details |
| :-: | --- | --- |
| 🧠 | **AI background removal** | Swap the background with one click and soften the edges |
| 🙂 | **Auto face alignment** | Face is sized and straightened to the official rules |
| 🌍 | **Photo sizes** | India, US, UK, Schengen, Canada, Australia or a custom size (India 35 × 45 mm is built in) |
| ✅ | **Photo check** | A live checklist while you edit |
| 💡 | **Light and colour** | Auto light, brightness, contrast, colour and warmth |
| 🖨️ | **Print sheets** | 8 photos on one 4 × 6 sheet, plus A4 sheets, with cut lines. 300 DPI. Download as PDF or JPG |
| 📝 | **Online forms** | Download as JPG or PNG with exact pixels, or compress to a KB limit (for example 20 to 50 KB, under 100 KB or under 200 KB) |
| 🤳 | **Selfie mode** | Take a photo with a face guide on screen |

> ⚠️ The photo check is a helper, not a guarantee. Rules change, so always confirm with the official guidelines.

## 🔒 Privacy

- 🧠 Everything runs **in your browser**, the AI models run on your own device
- 🚫 Photos are **never uploaded** anywhere
- 💾 Your photo is not saved, so refreshing the page deletes it

## 📸 Tips for a good photo

- Face a window so the light is even
- Look straight at the camera with your mouth closed
- Use a plain wall behind you and no glasses

## 🖥️ Run it locally

```bash
git clone https://github.com/wondermayank/passport-maker.git
cd passport-maker
python3 -m http.server
```

Then open `http://localhost:8000`.

> Opening `index.html` by double-click will **not** work, because browsers block the AI models on `file://`.

## 🚀 Deploy

1. Upload **everything in this folder** and keep the folder structure (`index.html`, `favicon.svg`, `lib/`, `models/`).
2. Serve it over http(s) on any static host (Cloudflare Pages, Vercel, Netlify or GitHub Pages).

## 🗂️ Files

| File | What it does |
| --- | --- |
| `index.html` | The whole app in one file: page, all CSS and all JavaScript |
| `favicon.svg` | Logo |
| `lib/mediapipe/`, `lib/ort/`, `models/` | AI runtime and models (large files, kept separate) |
| `404.html`, `_headers`, `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `ai.txt`, `humans.txt`, `.well-known/` | Hosting, SEO and AI-assistant files |
| `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE` | License files |

## 🧩 Third-party software

| Component | License |
| --- | --- |
| Google MediaPipe Tasks Vision 0.10.21 (`lib/mediapipe/`, `models/face_landmarker.task`) | Apache-2.0 |
| ONNX Runtime Web (`lib/ort/`) | MIT |
| MODNet portrait matting, quantized ONNX (`models/modnet.onnx`) | Apache-2.0 |
| Inter font (Google Fonts) | SIL OFL |

## 📜 License and credit

The code is **dual-licensed**. You can use it under either of:

- [MIT License](LICENSE-MIT)
- [Apache License 2.0](LICENSE-APACHE)

at your option. Both let you use, modify and share the code, but you **must keep the copyright notice and license** in every copy. If you pick Apache-2.0, you must also keep the [NOTICE](NOTICE) file. The third-party components above keep their own licenses.

If you use or fork this project, please give credit:

> Based on [Wonder ID](https://github.com/wondermayank/passport-maker) by [Wondermayank](https://wondermayank.in/)

## 📬 Contact

[![Website](https://img.shields.io/badge/WEBSITE-wondermayank.in-573AFC?style=for-the-badge)](https://wondermayank.in/)
[![Contact](https://img.shields.io/badge/CONTACT-wondermayank.in/contact-1f2937?style=for-the-badge)](https://wondermayank.in/contact)
[![Instagram](https://img.shields.io/badge/INSTAGRAM-wondermayank-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/wondermayank)
[![YouTube](https://img.shields.io/badge/YOUTUBE-@wondermayank-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@wondermayank)
[![Telegram](https://img.shields.io/badge/TELEGRAM-wondermayank-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/wondermayank)

<div align="center">

Made with ❤️ in India by **[Wondermayank](https://wondermayank.in/)**

</div>

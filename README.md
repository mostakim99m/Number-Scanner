# Number Scanner

A web app that reads Bangladeshi mobile numbers from paper, screens or photos with your phone's camera, and copies them in one tap.

**Live:** https://mostakim99m.github.io/Number-Scanner/

## Features

- **Auto-scan:** watches the camera and captures as soon as the image is sharp (built-in blur check). A manual shutter mode is also available.
- **Better focus:** uses the main lens, continuous autofocus and ~2× zoom; tap to focus; switch lens with 🔄 if the picture is blurry (your choice is remembered).
- **Offline reading:** Tesseract.js runs in the browser, no API key needed. Images are cleaned up (grayscale, contrast, upscaling) first.
- **AI fallback (optional):** any OpenAI-compatible vision API (Groq, OpenAI, local Ollama) reads handwriting and blurry photos when offline reading finds nothing.
- **Smart detection:** recognises `01712345678`, `01712-345678`, `017 1234 5678` and `+880…`.
- **Gallery upload**, **auto-copy** of the first number found, and battery-friendly camera handling.

## How to use

1. Open the live link (HTTPS is required for the camera) and allow camera access.
2. Hold the phone 20–30 cm from the number and keep it steady; auto mode scans by itself.
3. Blurry? Tap 🔄 to try another lens, or tap the screen to focus. Or tap 🖼️ to scan a saved photo.
4. Optional: in ⚙️ Settings, enter an API endpoint, key and a vision-capable model for AI reading, e.g. endpoint `https://api.groq.com/openai/v1/chat/completions`.

Some browsers (especially iOS Safari) block auto-copy without a tap; use the **Copy** button then.

## Privacy

- Images are never stored.
- With AI on, only the scan area is sent, and only to **your own** API provider.
- The API key stays in your browser (localStorage).

## Related

Android app with ML Kit, call / SMS / WhatsApp and bKash / Nagad shortcuts: `number-scanner-apk` (private).

## বাংলায় সংক্ষেপে

ক্যামেরা বা ছবি থেকে বাংলাদেশি মোবাইল নম্বর পড়ে এক চাপে কপি করার ওয়েব অ্যাপ। ইন্টারনেট ছাড়াই চলে; হাতের লেখার জন্য চাইলে নিজের AI API key দেওয়া যায়। উপরের লাইভ লিংক খুলে ক্যামেরার অনুমতি দিন, নম্বরের দিকে ধরুন।

---

Made by **Mostakim Alam**

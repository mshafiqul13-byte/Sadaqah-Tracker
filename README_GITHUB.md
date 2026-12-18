# Sadaqah Tracker — GitHub Pages & Android App (PWA) সেটআপ

এই ফোল্ডারের সব ফাইল GitHub-এ আপলোড করলেই আপনার অ্যাপটি আসল Android অ্যাপের মতো ইনস্টল হবে এবং **Recent Apps**-এ Chrome নয় বরং **Sadaqah Tracker**-এর নিজস্ব লোগো দেখাবে।

## ফাইল তালিকা
- `index.html` — মূল অ্যাপ
- `manifest.json` — অ্যাপের নাম, রঙ, `standalone` মোড ও লোগো কনফিগারেশন
- `sw.js` — অফলাইন সাপোর্ট ও ইনস্টলেশন Service Worker
- `icon-192.png` — অ্যাপ আইকন (192x192)
- `icon-512.png` — অ্যাপ আইকন (512x512)
- `icon-512-maskable.png` — Android Adaptive আইকন (Recent Apps ও হোম স্ক্রিনের জন্য)

## GitHub-এ আপলোড করার ধাপ
1. [GitHub](https://github.com)-এ নতুন একটি Public repository তৈরি করুন (যেমন: `sadaqah-tracker`)।
2. এই ZIP ফাইলটি আনজিপ করে **ভেতরের সব ৬টি ফাইল** সরাসরি repository-তে আপলোড (Add file → Upload files) করে **Commit changes** দিন।
3. Repository-র **Settings → Pages** অপশনে যান।
4. **Branch** থেকে `main` এবং ফোল্ডার `/ (root)` সিলেক্ট করে **Save** দিন।
5. ১–২ মিনিট পর পাওয়া `https://<your-username>.github.io/sadaqah-tracker/` লিংকটি ফোনের **Google Chrome**-এ খুলুন।
6. অ্যাপের ডানপাশের **Install App** বাটনে (অথবা Chrome মেনুর **Install app**) ট্যাপ করে ইনস্টল করুন।

ইনস্টল হয়ে গেলে হোম স্ক্রিনের **Sadaqah Tracker** আইকন থেকে ওপেন করবেন — তখন Browser বার ছাড়াই পূর্ণ স্ক্রিনে চলবে এবং Recent Apps-এ এই অ্যাপের নিজস্ব লোগো দেখাবে!

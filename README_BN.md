# Funny Voice — Android project source

এই প্রজেক্টে তোমার Pink Sound HTML-কে Funny Voice নামে Android WebView অ্যাপে রাখা হয়েছে এবং Android-এর `Display over other apps` অনুমতি ব্যবহার করে Bubble ও resizable Floating Window যোগ করা হয়েছে।

## এই প্যাকেজে কী আছে
- `app/src/main/assets/index.html` — সম্পাদিত সাউন্ড প্লেয়ার
- প্রতিটি সাউন্ডের জন্য আলাদা ছবি আপলোড/পরিবর্তন/মুছে ফেলার ব্যবস্থা
- সাউন্ড, ছবি, পছন্দ ও প্লে-হিস্ট্রি IndexedDB-তে সংরক্ষণ
- Backup JSON-এ ছবি ও অডিও দুটোই অন্তর্ভুক্ত
- Android `SYSTEM_ALERT_WINDOW` permission
- ড্র্যাগ করা যায় এমন Bubble
- Bubble চাপলে পূর্ণ সাউন্ড UI-সহ ছোট Floating Window
- Floating Window ড্র্যাগ, resize, minimize এবং close
- অ্যাপ আইকনে দেওয়া হয়েছে সরবরাহ করা Funny Voice artwork

## APK বানানোর নিয়ম
এই ZIP হলো Android Studio project source; এটি APK নয়। এই রানটাইমে Android SDK/Gradle build environment নেই, তাই এখানে APK compile করে ডিভাইসে পরীক্ষা করা সম্ভব হয়নি।

1. কম্পিউটারে Android Studio ইনস্টল করে চালু করো।
2. এই ZIP extract করে Android Studio-তে `Open` দিয়ে `FunnyVoice` project folder খোলো।
3. Android Studio-কে Gradle sync ও Android SDK Platform 35 ইনস্টল করতে দাও।
4. `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)` নির্বাচন করো।
5. APK তৈরি হলে Android Studio-র notification থেকে `locate` করে ফোনে ইনস্টল করো।
6. Funny Voice খুলে বাম পাশের menu → `Floating Icon` চাপো। Android-এর permission screen এলে `Allow display over other apps` চালু করো।
7. ফিরে এলে Bubble দেখা যাবে। Bubble টেনে সরানো যাবে; চাপলে Floating Window খুলবে। Header ধরে উইন্ডো সরাও, নিচের ডান পাশের ↘ ধরে resize করো; `−` চাপলে Bubble-এ মিনিমাইজ হবে, `×` চাপলে Bubble বন্ধ হবে।

## গুরুত্বপূর্ণ সীমাবদ্ধতা / পরীক্ষা
- APK এখানে compile হয়নি; Android Studio-তে প্রথম build এবং ফোনে বাস্তব পরীক্ষা আবশ্যক।
- Main app ও Floating Window একই AndroidX WebViewAssetLoader origin ব্যবহার করে, তাই IndexedDB-র একই লাইব্রেরি দেখানোর জন্য সেট করা হয়েছে; তবুও প্রথমবার ফোনে বাস্তব পরীক্ষা করে নিশ্চিত হবে।
- ছবি ও অডিও IndexedDB-তে থাকে। Android Settings থেকে অ্যাপের data clear করলে সেগুলো মুছে যাবে; নিয়মিত Backup রাখবে।
- Android-এর ব্যাটারি অপ্টিমাইজেশন কিছু ফোনে floating service বন্ধ করতে পারে। দরকার হলে Funny Voice-এর Battery setting-এ unrestricted/allow background activity বেছে নাও।
- কোনো অডিও ফাইলের format/codec Android WebView সমর্থন না করলে সেটি বাজবে না।

## Build settings
- Minimum Android: 6.0 (API 23)
- Compile SDK: 35
- Target SDK: 28 (Android 10-এর overlay flow সরল রাখার জন্য)
- Application ID: `com.funnyvoice.app`

## ফোন থেকেই বিনামূল্যে APK build করার বিকল্প

প্রজেক্টে `.github/workflows/build-apk.yml` রাখা হয়েছে। GitHub-এ নিজের repository-তে ZIP extract করে project files upload/push করার পর GitHub-এর **Actions** tab থেকে **Build Funny Voice APK** workflow চালাতে পারবে। সফল হলে ওই run-এর **Artifacts** অংশ থেকে `FunnyVoice-debug-apk` ডাউনলোড করবে। GitHub account লাগবে; repository public হলে source সবার দেখা যেতে পারে, তাই ব্যক্তিগত রাখতে চাইলে private repository ব্যবহার করবে (GitHub-এর free plan-এর বর্তমান Actions limit দেখে নেবে)।

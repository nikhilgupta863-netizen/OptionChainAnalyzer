OPTION CHAIN ANALYZER - ANDROID APP (sirf phone, PC ki zaroorat nahi)
=====================================================================
Ye app poori tarah phone ke andar chalta hai: Angel One se data seedha phone par aata hai,
signals phone par banate hain, history/trades phone par save hote hain. Koi server ya PC nahi.

APK BANANE KA TARIKA (ek baar, ~10 minute, free)
------------------------------------------------
1. https://github.com par free account banayein (agar nahi hai).
2. Naya repository banayein: "New repository" > naam: option-chain-app > "Private" > Create.
3. "uploading an existing file" link dabayein. Is ZIP ko extract karke andar ki SAARI files/folders
   (www, tools, .github, package.json, capacitor.config.json ...) drag & drop karein > "Commit changes".
   * Agar ".github" folder upload na ho: "Add file > Create new file" > naam mein likhein
     .github/workflows/build-apk.yml > build-apk.yml.txt ka poora text paste karein > Commit.
4. Upar "Actions" tab kholein > "Build Android APK" > "Run workflow". 5-8 minute mein green tick aayega.
5. Us run ko kholein > neeche "Artifacts" mein "OptionChainAnalyzer-apk" download karein (zip) > extract > app-debug.apk.
6. APK ko phone mein bhejein (WhatsApp/Drive/USB) > kholein > "Install unknown apps" allow karein > Install.

APP CHALANA
-----------
1. App kholein > Settings > Angel One API Key, Client Code, MPIN, TOTP Secret daalein > Save.
   Keys phone par encrypted save hoti hain aur kahin aur nahi jaatin (sirf Angel One ko jaati hain).
2. Pehli baar Angel One ki instrument list (~37 MB) download hogi - WiFi par karein. Phir roz ek baar.
3. Bina keys ke app SAMPLE (nakli) data dikhata hai.

DHYAN RAKHEIN
-------------
* Data tab hi refresh hota hai jab app khula ho (screen on). Background mein android app ko rok deta hai.
* History (trend chart, signals, trades) phone par save rehti hai; uninstall karne par mit jaati hai.
* Ye test/debug APK hai, Play Store ke liye nahi. Rule-based analysis hai, financial advice nahi. Orders place nahi hote.
* Agar Angel One "Invalid Token / rate limit" bataye to 1-2 minute ruk kar Refresh karein.

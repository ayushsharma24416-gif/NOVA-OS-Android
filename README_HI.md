# NOVA Assistant — Android 12

यह एक native Android Studio starter project है। इसमें minimal dark UI, tap-to-talk speech recognition, Hindi TTS, app launching (YouTube/WhatsApp/Chrome), Settings खोलना, phone dialer और Google Search शामिल हैं।

## जरूरी बातें
- यह अभी पूरा operating system नहीं है; Android app है।
- Voice recognition के लिए डिवाइस में compatible speech recognition service और अक्सर internet चाहिए।
- कॉल सीधे नहीं लगती: Dialer खुलता है ताकि आप नंबर देखकर call कर सकें।
- Always-on wake word अभी शामिल नहीं है। Android 12 में लगातार microphone service के लिए foreground service, persistent notification, battery policy और अलग wake-word engine चाहिए।
- AI chat के लिए server/API integration अभी placeholder scope में है; API key को APK में hard-code न करें।
- SMS भेजना, call log पढ़ना, दूसरे apps को मनमाने ढंग से control करना Android permissions/Play policy से सीमित है।

## Android Studio में खोलना
1. ZIP extract करें।
2. Android Studio खोलें → **Open** → `NOVA_OS_Android12` folder चुनें।
3. Gradle sync पूरा होने दें। JDK 17 और Android SDK Platform 35 install रखें।
4. फोन में Developer options और USB debugging enable करें।
5. USB से फोन जोड़ें, फोन पर USB debugging prompt में **Allow** दबाएँ।
6. Android Studio में अपना फोन चुनें और Run दबाएँ।
7. APK बनाने के लिए: **Build → Build Bundle(s) / APK(s) → Build APK(s)**।
8. APK सामान्यतः `app/build/outputs/apk/debug/app-debug.apk` में मिलेगा।

## USB से APK फोन में कॉपी करना
Windows File Explorer में फोन खोलें → Internal Storage → Download में `app-debug.apk` कॉपी करें।
फोन पर APK खोलें और जरूरत पड़ने पर उस file manager/browser को **Install unknown apps** अनुमति दें। फिर Install दबाएँ।

वैकल्पिक ADB:
`adb install -r app/build/outputs/apk/debug/app-debug.apk`

## Build note
यह project source/configuration के रूप में दिया गया है। इस environment में Android SDK/Gradle build नहीं चलाया गया, इसलिए APK compile होने का दावा नहीं है। Android Studio में sync/build errors आएँ तो error text भेजें; उन्हें ठीक किया जा सकता है।

## बिना Android Studio के मुफ्त Online APK Build (GitHub Actions)

1. GitHub पर account बनाएं/login करें: https://github.com
2. `New repository` दबाएं। नाम `NOVA-OS-Android` रखें।
3. Repository को **Public** चुनें (GitHub-hosted Actions public repositories में standard runner usage मुफ्त है)। ध्यान दें: Public करने पर source code सभी देख सकते हैं; इसमें कोई API key/password न डालें।
4. इस ZIP को extract करें और उसके अंदर की सभी files/folders (खासकर `.github` folder सहित) repository में upload करें। GitHub में `Add file` → `Upload files` इस्तेमाल कर सकते हैं।
5. `Commit changes` करें। फिर repository के **Actions** tab में `Build NOVA OS APK` workflow खोलें। अगर push से अपने-आप run न हुआ हो तो `Run workflow` दबाएं।
6. Build सफल होने पर workflow run के नीचे **Artifacts** में `NOVA-OS-debug-APK` डाउनलोड करें और ZIP extract करें। उसमें `app-debug.apk` होगा।
7. APK फोन में भेजें और install करें। Android 12 में जरूरत पड़ने पर Settings में उस file manager/browser के लिए “Install unknown apps” अनुमति दें।

यह workflow cloud पर APK build करता है; आपके laptop पर Android Studio या Android SDK install करने की जरूरत नहीं है। Build fail हो तो Actions के लाल error का screenshot भेजें।

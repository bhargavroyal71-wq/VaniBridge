# Install on other phones
1. Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s) > click "locate".
   File: app/build/outputs/apk/debug/app-debug.apk  (works on Android 8.0+)
2. Send it as a FILE (Google Drive / Telegram "send as file" / USB / Bluetooth). WhatsApp may corrupt APKs.
3. On the other phone: open the file > allow "Install unknown apps" for that app > Install.
   If Play Protect warns: "More details > Install anyway".
   If "App not installed": uninstall any older VaniBridge there first.

# Test the in-app call (needs the relay)
1. Deploy relay-server/ (Render.com free web service: Build `npm install`, Start `npm start`) -> https://NAME.onrender.com
2. local.properties: RELAY_URL=wss://NAME.onrender.com/room/     (rebuild + reinstall on BOTH phones)
3. Phone A: My=Telugu, Partner=Tamil.  Phone B: My=Tamil, Partner=Telugu.  Same room code on both > Start encrypted in-app call.
4. Both phones show the same 6-digit safety code. Use earphones to avoid echo.

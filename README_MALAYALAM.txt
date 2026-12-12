GBE INVERTER MONITOR - ANDROID STUDIO PROJECT

ഈ ZIP ഒരു Android Studio source project ആണ്; നേരിട്ട് install ചെയ്യാവുന്ന APK അല്ല.

APK ഉണ്ടാക്കാനുള്ള വിധം:
1. ZIP extract ചെയ്യുക.
2. Android Studio തുറക്കുക.
3. Open തിരഞ്ഞെടുക്കുക; GBE_Inverter_Monitor ഫോൾഡർ തുറക്കുക.
4. Gradle sync പൂർത്തിയാകാൻ കാത്തിരിക്കുക.
5. Build > Build Bundle(s) / APK(s) > Build APK(s) തിരഞ്ഞെടുക്കുക.
6. APK app/build/outputs/apk/debug/app-debug.apk എന്നിടത്ത് ലഭിക്കും.

ഉപയോഗം:
1. ESP32 ഓൺ ചെയ്യുക.
2. ഫോണിന്റെ Wi-Fi-യിൽ GBE_INVERTER തിരഞ്ഞെടുക്കുക.
3. Password: GBE12345
4. GBE Inverter Monitor app തുറക്കുക.

App ESP32 dashboard URL http://192.168.4.1/ തുറക്കുന്നു.
ESP32 web server പ്രവർത്തിക്കണം. Wi-Fi dashboard ആദ്യം browser-ൽ തുറന്ന് പരിശോധിക്കുക.

കുറിപ്പ്:
- ഇത് WebView അടിസ്ഥാനമാക്കിയുള്ള Android app ആണ്.
- നിലവിലെ ESP32 code-ൽ voltage/current values യഥാർത്ഥമായി decode ചെയ്യുന്നില്ല;
  inverter protocol decode ചേർത്തശേഷമേ യഥാർത്ഥ readings കാണൂ.
- Android Studio/Gradle ഉപയോഗിച്ച് APK build ചെയ്യണം.

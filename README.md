# Kreativ kalkulyator (Android APK)

HTML kalkulyator Capacitor orqali Android ilovaga aylantiriladi.
APK GitHub Actions yordamida avtomatik yig'iladi.

## Qanday ishlatish

1. GitHub'da yangi repozitoriy oching (masalan `kalkulyator-apk`).
2. Shu loyihadagi barcha fayllarni (`.github` papkasi bilan) repozitoriyga yuklang.
3. `main` branchga push qiling. Actions bo'limida **APK yaratish** ishi o'zi ishga tushadi
   (yoki Actions → APK yaratish → Run workflow).
4. 3-5 daqiqadan keyin ish tugagach, sahifa pastidagi **Artifacts** ichidan
   `kalkulyator-apk` ni yuklab oling, zipni oching va `app-debug.apk` ni telefonga o'rnating.

## Tuzilma

- `www/index.html` - kalkulyatorning o'zi
- `capacitor.config.json` - ilova nomi va ID
- `package.json` - Capacitor 6 bog'liqliklari
- `.github/workflows/build-apk.yml` - APK yig'ish jarayoni

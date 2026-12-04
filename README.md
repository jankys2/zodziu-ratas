# Žodžių ratas – Android programėlė

Žaidimas veikia be interneto: visas jis yra faile `app/src/main/assets/index.html`,
kurį Android WebView atidaro programėlės viduje. Progresas saugomas telefone.

## A būdas: GitHub (nereikia nieko diegti)
1. Sukurk naują GitHub repozitoriją ir įkelk visą šį aplanką (kartu su `.github`).
2. Skiltyje **Actions** pasileis „Build APK“ (~3–5 min.).
3. Atsidaryk baigtą paleidimą → **Artifacts** → `zodziu-ratas-apk` → parsisiųsk ZIP, jame `app-debug.apk`.

## B būdas: Android Studio
1. File → Open → pasirink šį aplanką. Leisk jam parsisiųsti, ko trūksta.
2. Build → Build App Bundle(s) / APK(s) → **Build APK(s)**.
3. APK bus `app/build/outputs/apk/debug/app-debug.apk`.

## Įdiegimas telefone
Nusiųsk `app-debug.apk` į telefoną (pvz., Google Drive ar laidu), atidaryk jį ir leisk
diegti „iš nežinomų šaltinių“, kai telefonas paklaus.

## Atnaujinimas
Pakeitus žaidimą, pakeisk `app/src/main/assets/index.html` ir `app/build.gradle`
padidink `versionCode` – tada naują APK galėsi įdiegti ant senojo, progresas išliks.

# Podaci za aplikaciju Željko parking

`cities.json` sadrži gradove, zone, SMS brojeve i cene parkinga u Srbiji.
Aplikacija ga preuzima da bi ažurirala podatke bez nove instalacije.
Pri svakoj izmeni povećati broj `version`, inače telefoni neće preuzeti novu verziju.

## Nova verzija aplikacije

`app/version.json` opisuje najnoviju verziju, a `app/Zeljko-parking.apk` je njen APK.
Aplikacija (od verzije 0.4.0) proverava `versionCode` i nudi preuzimanje i instalaciju.
Pri svakom novom izdanju zameniti APK i povećati `versionCode` (isti kao u app/build.gradle.kts).

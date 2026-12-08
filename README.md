# DS Vision — Projet Android (WebView)

Projet Android prêt à compiler pour **https://discount-senegal.com/dsvision**.

## Fonctionnalités incluses
- Chargement plein écran de `https://discount-senegal.com/dsvision`
- JavaScript, cookies, stockage local (DOM Storage) et sélection de fichiers / caméra activés
- Navigation arrière avec le bouton Retour Android
- Rafraîchissement par glissement (Pull-to-Refresh) et barre de progression
- Ouverture native des liens externes (WhatsApp, appels `tel:`, e-mails `mailto:`)
- Écran hors-ligne en français avec bouton **Réessayer**

## Option 1 : Compiler l'APK gratuitement via GitHub Actions (sans Android Studio)
1. Créez un dépôt sur GitHub et importez tous les fichiers de ce dossier.
2. Ouvrez l'onglet **Actions** → **Build DS Vision APK** → **Run workflow**.
3. Une fois le build terminé (~2 minutes), téléchargez **dsvision-debug-apk** dans la section **Artifacts** pour obtenir `app-debug.apk`.

## Option 2 : Compiler l'APK sur votre ordinateur avec Android Studio
1. Installez [Android Studio](https://developer.android.com/studio).
2. Ouvrez ce dossier (**File → Open**).
3. Laissez Gradle synchroniser le projet.
4. Cliquez sur **Build → Build Bundle(s) / APK(s) → Build APK(s)** pour générer `app/build/outputs/apk/debug/app-debug.apk`.
   - Pour publier sur le Google Play Store, utilisez **Build → Generate Signed App Bundle / APK**.

## Personnalisation rapide
- **Nom de l'application** : `app/src/main/res/values/strings.xml`
- **URL de départ** : `START_URL` dans `app/src/main/java/com/discountsenegal/dsvision/MainActivity.kt`
- **Icône de l'application** : remplacez `ic_launcher.png` et `ic_launcher_round.png` dans les dossiers `app/src/main/res/mipmap-*`

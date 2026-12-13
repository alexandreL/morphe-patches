# 👋🧩 Morphe Patches template

Template repository for Morphe Patches.

## ❓ About

Patches for apps I like.

<!-- TODO: Update this about section with a brief introduction/summary about this repo and what it offers. -->

### How to use these patches

Click here to add these patches to Morphe: https://morphe.software/add-source?github=alexandreL/morphe-patches

## 🩹 Patches list

<!-- PATCHES_START EXPANDED -->
> **[v1.1.0](https://github.com/alexandreL/morphe-patches/releases/tag/v1.1.0)**&nbsp;&nbsp;•&nbsp;&nbsp;`main`&nbsp;&nbsp;•&nbsp;&nbsp;9 patches total
<details open>
<summary>📦 Wim Hof Method&nbsp;&nbsp;•&nbsp;&nbsp;6 patches</summary>
<br>

**🎯 Supported versions:**

| 80.1.37 |
| :---: |

| 💊&nbsp;Patch | 📜&nbsp;Description | ⚙️&nbsp;Options |
|----------|----------------|-----------|
| [Disable Facebook app events](#disable-facebook-app-events) | Neutralise l'envoi des events applicatifs vers le SDK Facebook. |  |
| [Disable Sentry](#disable-sentry) | Empêche l'initialisation du SDK Sentry (crash reporting et télémétrie). |  |
| [Disable tracking defaults](#disable-tracking-defaults) | Désactive Firebase Analytics, Crashlytics et les events Facebook par défaut, et retire la permission AD_ID. |  |
| [Make app debuggable (dev)](#make-app-debuggable-dev) | Active android:debuggable pour inspecter les données locales avec run-as. À réserver au debug, ne pas publier. |  |
| [Remove PairIP license check](#remove-pairip-license-check) | Désactive le contrôle de licence PairIP qui ferme l'application lorsqu'elle n'est pas installée par le Play Store. |  |
| [Skip onboarding](#skip-onboarding) | Marque l'introduction sécurité, les demandes Health Connect et les notifications comme déjà faites, pour ne plus les revoir à chaque installation. |  |

</details>

<details open>
<summary>📦 Asana Rebel&nbsp;&nbsp;•&nbsp;&nbsp;3 patches</summary>
<br>

**🎯 Supported versions:**

| 6.29.0.7409 |
| :---: |

| 💊&nbsp;Patch | 📜&nbsp;Description | ⚙️&nbsp;Options |
|----------|----------------|-----------|
| [Skip privacy consent screen](#skip-privacy-consent-screen) | A fresh guest account has no privacyPolicy/termsOfService flags, so the app would open the consent screen right after the splash. This disables that check. |  |
| [Skip sign up and login](#skip-sign-up-and-login) | Lands on the home screen instead of the onboarding funnel: the app keeps using the anonymous guest account it already creates in the background. |  |
| [Unlock Asana Rebel Pro](#unlock-asana-rebel-pro) | Makes the app always behave as if an active subscription exists: premium workouts, yoga stories, recipes, songs and downloads are unlocked. |  |

</details>

<!-- PATCHES_END -->

### 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches .mpp file is found in `patches/build/libs/patches-*.mpp`
- Patch the mpp file using [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop)
  like any other patch bundle.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for more information.

## 📜 License

UserXYZ Patches are licensed under the [GNU General Public License v3.0](LICENSE)

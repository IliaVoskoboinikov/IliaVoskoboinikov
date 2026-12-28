<p align="right"><b>English</b> · <a href="https://github.com/IliaVoskoboinikov/IliaVoskoboinikov/blob/main/README.ru.md">Русский</a></p>

<h1 align="center">Ilia Voskoboinikov</h1>
<p align="center"><b>Android Engineer</b> · Kotlin · Jetpack Compose · Kotlin Multiplatform · 5+ years of professional experience</p>

<p align="center">
  <a href="https://github.com/IliaVoskoboinikov/cv/blob/main/ilia_voskoboinikov_android_cv_en.pdf"><img src="https://img.shields.io/badge/CV_PDF-181717?style=for-the-badge&logo=github&logoColor=white" alt="CV"></a>
  <a href="https://t.me/VoskoboinikovIS"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="mailto:ilia.voskoboinikov@mail.ru"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to_work-2EA44F?style=flat-square" alt="Open to work">
  <img src="https://img.shields.io/badge/5_apps-Google_Play-3DDC84?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play">
  <img src="https://img.shields.io/badge/2_apps-Kotlin_Multiplatform-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin Multiplatform">
  <!--installs-total--><img src="https://img.shields.io/badge/111,000+-installs-1F6FEB?style=flat-square" alt="Installs"><!--/installs-total-->
</p>

## 👋 About me

I’m an Android developer with 5+ years of professional experience building apps for businesses and consumers. I work on every stage of development, from defining requirements and designing the architecture to publishing on Google Play and supporting apps after launch.

I build new apps in Kotlin and modernize existing ones. I migrate screens to Jetpack Compose, make features work offline and automate testing and releases.

I’ve also published five apps on Google Play and used Kotlin Multiplatform to share code between Android and iOS.

I mentor developers, conduct technical interviews, speak at conferences and write about Android development.

[Work experience](https://github.com/IliaVoskoboinikov/cv) · [Finance Manager source code](https://github.com/IliaVoskoboinikov/Finance-Manager)

## 🏦 [Finance Manager](https://github.com/IliaVoskoboinikov/Finance-Manager)

A personal finance app that saves transactions locally in Room and syncs them with WorkManager. Each feature has separate API and implementation modules. CI checks the dependencies between them.

<p align="center">
  <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/Finance-Manager/master/docs/screens/expenses.jpeg" width="17%" alt="Expenses">
  <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/Finance-Manager/master/docs/screens/accounts.jpeg" width="17%" alt="Accounts">
  <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/Finance-Manager/master/docs/screens/analytics.jpeg" width="17%" alt="Analytics">
  <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/Finance-Manager/master/docs/screens/category.jpeg" width="17%" alt="Categories">
  <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/Finance-Manager/master/docs/screens/settings.jpeg" width="17%" alt="Settings">
</p>

[Architecture](https://github.com/IliaVoskoboinikov/Finance-Manager/blob/master/docs/architecture.md) · [Data sync](https://github.com/IliaVoskoboinikov/Finance-Manager/blob/master/docs/synchronization.md) · [CI](https://github.com/IliaVoskoboinikov/Finance-Manager/actions/workflows/ci.yml) · [Kotlin design patterns](https://github.com/IliaVoskoboinikov/design-patterns)

## 📲 Published apps

| App | Installs | Stack |
|---|---|---|
| **[Coin: Yes/No](https://play.google.com/store/apps/details?id=v500a5v.ilua.admin.monetka&hl=en)** · [App Store](https://apps.apple.com/us/app/coin-yes-no/id6756816990)<br><sub>Coin-flip simulator for quick decisions. Android and iOS from a single codebase; the iOS version is published under a partner's account.</sub> | **<!--installs:v500a5v.ilua.admin.monetka-->100K+<!--/installs-->** | Kotlin Multiplatform · Compose Multiplatform · Koin · Firebase |
| **[Mafia: Card Game](https://play.google.com/store/apps/details?id=soft.divan.mafia&hl=en)**<br><sub>Offline host for the Mafia party game: up to 30 players, automatic role assignment.</sub> | **<!--installs:soft.divan.mafia-->5K+<!--/installs-->** | Kotlin · Compose (Material 3) · Hilt · DataStore · Play Billing · Yandex Ads |
| **[Password Generator](https://play.google.com/store/apps/details?id=soft.divan.admin.password&hl=en)**<br><sub>Strong passwords with configurable length and character sets.</sub> | **<!--installs:soft.divan.admin.password-->1K+<!--/installs-->** | Kotlin Multiplatform · Compose Multiplatform · Coroutines · Firebase |
| **[Rubik's Timer](https://play.google.com/store/apps/details?id=soft.divan.rubik_sclock&hl=en)**<br><sub>Speedcubing timer: millisecond precision, scrambles, solve statistics.</sub> | **<!--installs:soft.divan.rubik_sclock-->5K+<!--/installs-->** | Kotlin 2.3 · Compose (Material 3) · Hilt + KSP · Room · DataStore |
| **[World Words](https://play.google.com/store/apps/details?id=soft.divan.world.words&hl=en)**<br><sub>Vocabulary flashcards with categories and account sync.</sub> | **<!--installs:soft.divan.world.words-->500+<!--/installs-->** | Kotlin · XML + Navigation · Koin · Room · Paging 3 · Firebase (Auth, Firestore, App Check) |

<sub>Installs — Google Play data, updated automatically every week.</sub>

## 🛠 Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=kotlin,java,androidstudio,gradle,firebase,git,github,figma&theme=dark" alt="Tech stack">
</p>

|  |  |
|---|---|
| **Languages & platforms** | Kotlin, Java, Android, Kotlin Multiplatform (Android + iOS) |
| **UI** | Jetpack Compose, Compose Multiplatform, Material 3, Navigation 3, XML, Custom Views, Lottie, YCharts, Glide |
| **Architecture** | Clean Architecture, MVVM, SOLID, multi-module with `api` / `impl` split |
| **DI** | Hilt, Dagger 2, Koin |
| **Async & background** | Coroutines, Flow, WorkManager, FCM |
| **Data** | Room, SQLite, DataStore, Paging 3, kotlinx.serialization, multiplatform-settings |
| **Networking & backend** | Retrofit, OkHttp, Ktor, WebSockets, Firebase (Auth, Firestore, Storage, App Check) |
| **Security** | Biometric, security-crypto, OAuth (Yandex Auth SDK), JWT |
| **Testing** | JUnit, MockK, Mockito, Robolectric, AssertJ, Espresso, Kover |
| **Code quality** | Detekt (+ Compose rules), ktlint, Android Lint with custom checks, Spotify Ruler |
| **Build & CI/CD** | Gradle KTS, version catalog, convention plugins, KSP, GitHub Actions |
| **Product** | Google Play Billing, Play In-App Review, Yandex MobileAds, Crashlytics, Analytics |

## 📊 GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github_dark/0-profile-details.svg">
    <img width="99%" src="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github/0-profile-details.svg" alt="Profile details">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github_dark/3-stats.svg">
    <img width="49%" src="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github/3-stats.svg" alt="Stats">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github_dark/2-most-commit-language.svg">
    <img width="49%" src="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github/2-most-commit-language.svg" alt="Top languages by commits">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github_dark/4-productive-time.svg">
    <img width="49%" src="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/main/profile-summary-card-output/github/4-productive-time.svg" alt="Productive time">
  </picture>
</p>

<sub>Cards are regenerated daily by GitHub Actions and stored in this repository — no third-party services.</sub>

## 📫 Contacts

- 📧 **Email:** [ilia.voskoboinikov@mail.ru](mailto:ilia.voskoboinikov@mail.ru)
- 📱 **Telegram:** [@VoskoboinikovIS](https://t.me/VoskoboinikovIS)
- 📄 **CV:** [PDF](https://github.com/IliaVoskoboinikov/cv/blob/main/ilia_voskoboinikov_android_cv_en.pdf)

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/IliaVoskoboinikov/IliaVoskoboinikov/output/github-snake.svg" alt="Snake eating contributions">
  </picture>
</p>

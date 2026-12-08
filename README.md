<div align="center">

**English** · [Português (Brasil)](README.pt-BR.md)

<img src="docs/img/banner.svg" alt="Sessão" width="100%" />

<h1>Sessão</h1>

<p><b>Your movie and TV watchlist, in your pocket.</b><br/>
What you are watching, which episode you stopped at, and where it streams in Brazil.</p>

<a href="https://github.com/Vicente-PIlonetto/SessaoMovies/releases/latest"><img src="https://img.shields.io/github/v/release/Vicente-PIlonetto/SessaoMovies?label=download&style=for-the-badge&color=e2b252&labelColor=1b1a18" alt="Download the latest release" /></a>
<img src="https://img.shields.io/badge/Android-8%2B-e2b252?style=for-the-badge&labelColor=1b1a18" alt="Android 8 or newer" />
<img src="https://img.shields.io/badge/license-GPL--3.0-e2b252?style=for-the-badge&labelColor=1b1a18" alt="GPL-3.0 license" />

</div>

<br/>

<p align="center">
  <img src="docs/img/inicio.jpg" width="23%" alt="Home" />
  <img src="docs/img/descobrir.jpg" width="23%" alt="Discover" />
  <img src="docs/img/agenda.jpg" width="23%" alt="Weekly schedule" />
  <img src="docs/img/voce.jpg" width="23%" alt="Your statistics" />
</p>

<p align="center"><sub>The interface is in Brazilian Portuguese.</sub></p>

## Overview

Sessão ("session", as in a movie screening) is an Android app for tracking movies and TV series. It keeps everything on the phone: there is no server and no account. Title data comes from TMDB, and syncing with Trakt and importing from Letterboxd are optional.

## Motivation

Between a series that came back after a year and a movie someone recommended, it is hard to remember which episode you stopped at and which service has it. Sessão keeps track of that: one tap marks the episode you just watched, it tells you when the next one airs, and it shows where to watch in Brazil with your own services first.

## Features

- **Episode-by-episode tracking.** The +1 button marks the next episode and moves to the next season on its own; long-press it to jump to a specific episode. A series moves to *Up to date* when you reach the latest aired episode, back to *Watching* when a new one airs, and to *Finished* when it ends.
- **Scores your way.** Letters (F to S), 5 stars, colored faces, 0–10 or 0–100, with two scales side by side if you want.
- **Schedule.** The week day by day and a monthly calendar with a poster on each day, for your list or for everything on air.
- **Where to watch in Brazil.** Subscription, free, rent and buy, with your services first. Tapping a service opens its app, and Sessão can notify you when something on your list arrives on a service you subscribe to.
- **Discover.** Search, trending, Top 10, popular, in theaters, coming to streaming and what is on your services, with genre and service filters and a random pick from your watchlist.
- **Trakt and Letterboxd.** With a Trakt account, watched episodes and movies, scores and the watchlist stay the same on both sides, and a Social tab shows what the people you follow are watching. With a Letterboxd username, the movies you log there come in as watched, with score and date; the full history can be imported, and a file can be generated to send your Sessão history back.
- **Statistics.** Movies, series, episodes, time watched, mean score, score distribution, top genres and a month-by-month history.
- **Customization.** Light, dark or black theme, accent color with a matching icon, Home category order, and a profile with name, bio, photo, color, banner, animated background and favorite titles.
- **Works offline.** Everything on your list opens without a connection, posters included. Only search and Discover need the internet.

## Installation

1. Download **SessaoMovies.apk** from the [releases page](https://github.com/Vicente-PIlonetto/SessaoMovies/releases/latest).
2. Open the file on your phone. If Android asks, allow **install unknown apps** for your browser or file manager.
3. Open Sessão. There is no login: everything stays on your phone.

To update, install the new APK over the old one. Your list, scores and settings are kept.

## Usage

- **Mark your streaming services** on the first-run prompt or in *You > Settings > My streaming services*. They show first under "Where to watch" and filter Discover.
- **Search for a title** with the magnifier on Home and tap *Add*.
- **Turn on notifications** in *Settings > Notifications* for new episodes and for titles arriving on your services.
- **TMDB key.** The released APK includes one. If it stops working, or if you built the app yourself, create a free key at [themoviedb.org](https://www.themoviedb.org/settings/api) and paste it in *Settings > TMDB key*. Both the v3 API key and the v4 read token work.
- **Trakt.** In *Settings > Trakt*, tap *Sign in*, open trakt.tv/activate and type the code shown. Sync runs once a day and when you pull to refresh on Home.
- **Letterboxd.** In *Settings > Letterboxd*, enter your username and turn on *Sync*. For your full history, export your data on Letterboxd (*Settings > Data > Export your data*) and import the .zip in Sessão.

## Technology stack

| Area | Choice |
| --- | --- |
| Language and UI | Kotlin, Jetpack Compose, Material 3 |
| Network | Retrofit, OkHttp and kotlinx.serialization |
| Local storage | Room (titles, list, watched episodes, episode cache), DataStore (settings) |
| Background work | WorkManager (daily refresh and notifications) |
| Images | Coil 3 |
| Data sources | TMDB API (titles and JustWatch streaming data), Trakt API, Letterboxd RSS feed and export files |
| CI | GitHub Actions: unit tests and a release APK on every `v*` tag |
| Targets | minSdk 26 (Android 8), targetSdk 36, JDK 17 |

## Architecture

```text
app/src/main/java/dev/viko/sessao/
  domain/            models; progress, status, score and "where to watch" rules (pure, unit tested)
  data/api/          TMDB client (Retrofit + kotlinx.serialization), pacing and HTTP 429 handling
  data/db/           Room: titles, list items, watched episodes, episode cache
  data/repo/         list (rules applied) and titles (details, seasons, Discover)
  data/letterboxd/   RSS feed, exported .zip and import CSV
  data/trakt/        device-code login, encrypted token and Trakt sync
  data/sync/         daily refresh (WorkManager) and notifications
  data/backup/       JSON backup
  ui/                theme, components, navigation and screens (Jetpack Compose)
```

Decisions worth knowing about:

- **Local first.** The phone is the source of truth. Room holds the list and watched episodes, so the app works offline and needs no backend. A JSON backup covers moving to a new phone.
- **Status from rules, not from buttons.** Whether a series is *Watching*, *Up to date* or *Finished* is derived from watched episodes and air dates in `domain/`, which keeps it testable and consistent after each refresh.
- **Trakt without a client secret.** Login uses the OAuth device-code flow, so the APK never ships a secret. The session is stored encrypted with AES-GCM and a key in the Android Keystore.
- **Letterboxd without an API.** Letterboxd does not open its API to personal projects, so Sessão reads the public RSS feed of your profile for new entries, imports the official export .zip for history, and writes a CSV in Letterboxd's import format to go the other way.
- **Keys stay out of Git.** The TMDB key and Trakt client ID come from `local.properties` locally and from repository secrets in GitHub Actions.

## Building from source

Requirements: JDK 17 or newer, the Android SDK with platform 36, and a free TMDB API key.

1. Create `local.properties` in the project root (it is in `.gitignore`):

   ```properties
   sdk.dir=/path/to/android-sdk
   TMDB_API_KEY=your_v3_key
   # Optional: Trakt sign-in and sync
   TRAKT_CLIENT_ID=your_trakt_app_client_id
   ```

2. Build:

   ```bash
   ./gradlew assembleDebug     # debug APK in app/build/outputs/apk/debug/
   ./gradlew assembleRelease   # R8-minified APK in app/build/outputs/apk/release/
   ```

Without a TMDB key the app builds, but search, Discover and refresh show a "missing key" notice. Release builds are signed with the debug key on purpose, so a new APK installs over the old one. To publish a release, bump `versionCode` and `versionName` in `app/build.gradle.kts` and push a `v*` tag; the workflow in `.github/workflows/release.yml` does the rest.

More detail, in Portuguese: [docs/DESENVOLVIMENTO.md](docs/DESENVOLVIMENTO.md).

## Testing

```bash
./gradlew testDebugUnitTest
```

45 unit tests in 9 classes cover progress and status rules, scores, streaming provider ordering, list entries, the Pix payload, Trakt sync rules and feed parsing, and Letterboxd parsing (with a sample feed in `app/src/test/resources/`). The release workflow runs them before building.

## Known limitations

- The interface is in Brazilian Portuguese only. The code has a translation layer, but no translation files ship yet and the language option is not in the settings.
- Letterboxd sync is one-way (Letterboxd to Sessão); going back requires uploading the generated CSV on letterboxd.com/import.
- "Where to watch" data comes from JustWatch through TMDB and is refreshed once a day, so catalog changes can take a day or two to show up.
- Anime appears like any other TMDB series; there is nothing specific for it.
- Not published on the Play Store; installation is by APK, signed with the debug key.

## Privacy

Sessão talks to TMDB (title data and where to watch) and, only if you turn them on, to Trakt and to your public Letterboxd feed. There are no ads, no accounts and no data collection. Your list, scores and watched episodes stay on the phone.

## Contributing

Open an [issue](https://github.com/Vicente-PIlonetto/SessaoMovies/issues/new/choose) to report a bug or suggest an idea. For code, see [CONTRIBUTING.md](CONTRIBUTING.md) (in Portuguese).

## Support the project

Sessão is free, has no ads and is open source. Donations go through Pix (Brazil's instant payment system). In the app: *You > Settings > About > Support the project (Pix)*.

<p align="center"><img src="docs/img/pix.png" width="180" alt="Pix QR code" /></p>

Pix copy-and-paste code:

```
00020126580014br.gov.bcb.pix0136274972f2-15d1-406e-b968-a072d0b6fbaf5204000053039865802BR5917Vicente Pilonetto6009Concordia62070503***630408C6
```

## License

Distributed under the [GNU GPL 3.0](LICENSE). You may use, study, modify and share it; modified versions that you distribute must also be open source.

<div align="center">
<br/>
<sub>Movie and TV data from <a href="https://www.themoviedb.org">TMDB</a>. This app uses the TMDB API but is not endorsed or certified by TMDB.<br/>
Streaming data: <a href="https://www.justwatch.com/br">JustWatch</a>.<br/>
Sessão is not affiliated with TMDB, Trakt or Letterboxd.<br/>
IBM Plex Sans and IBM Plex Mono fonts, under the SIL Open Font License.</sub>
</div>

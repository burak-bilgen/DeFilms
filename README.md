# DeFilms

A SwiftUI app for discovering films with TMDB: search, curated sections, personal lists and on-device recommendations.

<p>
  <img src="Screenshots/Movies-Dark.png" width="220" alt="Browse screen">
  <img src="Screenshots/MovieDetail-Dark.png" width="220" alt="Film detail screen">
  <img src="Screenshots/Lists-Dark.png" width="220" alt="Lists screen">
</p>

## Features

- Search with year, rating, genre and sort filters, plus recent searches
- Detail pages with trailer, cast, watch providers, gallery and similar titles
- Multiple custom lists
- Mood-based picks using Apple Foundation Models, with a fallback when the model is unavailable
- English, Turkish and Arabic, including right-to-left layout
- Local account with Keychain storage and biometrics

## Implementation notes

- MVVM with coordinators: view models own screen state, coordinators own navigation
- Search and pagination ignore responses that arrive out of order
- Core Data for persistence, URLSession with async/await for networking
- Unit and UI tests, with seeded launch arguments for repeatable UI flows

## Running it

You need Xcode and a [TMDB API key](https://www.themoviedb.org/settings/api). The app targets iOS 16.6 and later.

```bash
cp Config/Secrets.xcconfig.example Config/Secrets.xcconfig
```

Set `TMDB_API_KEY` in that file, open `DeFilms.xcodeproj` and run the `DeFilms` scheme.

This product uses the TMDB API but is not endorsed or certified by TMDB.

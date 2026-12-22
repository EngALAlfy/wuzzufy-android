# Wuzzufy - Job Listings App

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Flutter app that collects job openings from different sources in one place. Users browse jobs by category or source, search, save jobs, and open the original posting.

## Tech stack
- Flutter / Dart (SDK `>=2.7.0 <3.0.0`, pre null-safety)
- State management: Provider
- Networking: Dio, `json_serializable` models
- Sembast (saved jobs), SharedPreferences
- Firebase Cloud Messaging, local notifications, AdMob

## Features
- Job, category and provider (job source) models loaded from a REST API
- Browse jobs by category or by provider, with paging
- Search across jobs, categories and providers
- Save jobs locally and view them on a saved-jobs screen
- Open the original job posting in an in-app WebView or the browser, and share it
- User sign up and login
- Intro screens, offline screen, push notifications, deep links

## Getting started
This project targets Flutter 2.x.
```bash
flutter pub get
flutter run
```

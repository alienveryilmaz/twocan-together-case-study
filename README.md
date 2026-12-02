# TwoCAN Together

**An iOS and Android app for finding people to do things with.**

TwoCAN Together helps people find a hiking partner, someone to go to a concert with, or a collaborator for a side project. Members pick interests from 18 activity categories, discover people nearby, and open a conversation after a mutual Connect. Temperament, character, and personality assessments give members more context about how they might get along.

The Community feed gives members another way to meet around shared interests through text and photo posts, polls, and threaded replies.

[Try the interactive web demo](https://www.twocan.app/#discovery) · [View the iOS beta on TestFlight](https://testflight.apple.com/join/De44gQS9)

## My contributions

I worked on TwoCAN Together in a two-person engineering team, across the React Native client, Firebase backend, and iOS beta release.

| Area | What I worked on |
| --- | --- |
| **Onboarding and migration** | Updated the activity catalogue while preserving existing selections when choices moved between categories. Added localized onboarding voice and synchronized the mascot animation with speech. |
| **Community and privacy** | Addressed iOS feed rendering and photo loading issues. Updated Realtime Database rules and the client together so online and last-seen information respects member settings, connection status, and blocks. |
| **Connect and membership** | Worked across mobile, Cloud Functions, and the admin panel on incoming Connect access and recurring benefits. Kept spent credits from being restored early when subscriptions renewed or existing memberships were reconciled. |
| **iOS delivery** | Worked on Sign in with Apple, onboarding and account lifecycle fixes, and preparing the external TestFlight build. |

## Engineering deep dive

### Discovery with bounded Firestore queries

The team replaced collection-wide scans with indexed activity queries and expanding geohash cells. The backend applies discovery preferences and safety exclusions, ranks eligible profiles by activity overlap and distance, and carries a session cursor across requests. Compatibility scores can load after the first cards are visible, so score calculation stays off the initial render path.

**Benchmark.** In an in-memory benchmark with **60,000 synthetic profiles**, the first **10-card** page fetched **62 candidate documents** and made **20 count queries**. A separate Firestore Emulator fixture exercised the query and pagination path.

### Browsing and connecting are separate actions

The React Native deck keeps a four-card window mounted and runs gesture transitions on the UI thread with Reanimated. Members can browse and revisit profiles freely. A Connect or Super Connect is an explicit action, and chat opens after both people connect. That separation gives passive browsing, sending a request, and opening a conversation distinct states to test.

### Safety rules follow the user flow

Photo moderation gates profile visibility. Members can defer face verification, and the verification badge requires a completed liveness check. The app supports blocking and reporting from profiles and chat. Server-side checks enforce access to protected data, with Firebase Emulator coverage for permission and transaction behavior.

## How the system fits together

| Surface | Implementation |
| --- | --- |
| **Mobile** | React Native CLI, TypeScript and JavaScript, Reanimated, and FastImage. The app supports English, Turkish, and German. |
| **Backend** | Firebase Authentication, Firestore, Realtime Database, Cloud Functions, Cloud Storage, and Firebase Cloud Messaging. Firestore stores durable product data. Realtime Database handles live chat and presence. |
| **Web and operations** | Next.js product site with an interactive discovery demo, plus a protected Next.js admin panel for moderation and operations. |
| **Delivery and testing** | GitLab CI, Jest, Firebase Emulator tests, Android JavaScript bundle checks, and Next.js production builds. |

The product source code is private. This repository documents the product and engineering work.

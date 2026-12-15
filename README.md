# Anomaly Radar

AnomalyRadar 📡

Natural Anomaly & Mystery Tracker – a mobile application built with React Native (Expo, TypeScript). The app combines real-time global natural event tracking from two public external APIs, a relational SQLite local database with caching, and device hardware sensors for field observation logging.

Key Features

Global Anomaly Radar: Displays active natural phenomena (volcanic eruptions, severe storms, wildfires, sea/lake ice anomalies, etc.) via the NASA EONET API v3 with real-time search, category filtering, and pull-to-refresh (RefreshControl).

Event Details & Environmental Context: Calculates straight-line distance (Haversine formula) from the user's current GPS coordinates to the event and fetches local weather/environmental conditions at the event coordinates from a second public source (Open-Meteo API).

Field Journal with Sensors: Enables creating personal observation entries with photo capture via camera or gallery (expo-image-picker), automatic GPS coordinate lookup (expo-location), and tactile feedback (expo-haptics).

Local Relational Database (SQLite) & Offline Support: Stores cached events, bookmarked anomalies, and field reports in three linked tables (cached_events, bookmarks, field_reports) via expo-sqlite, ensuring smooth access even without an internet connection.

Tech Stack

Framework & Language: React Native, Expo SDK, Expo Router, TypeScript

Local Database: expo-sqlite (3 relationally linked tables with foreign keys)

Public External APIs:

NASA EONET API v3 (global natural events)

Open-Meteo API (local weather and environmental data)

Device Sensors: expo-location, expo-image-picker, expo-haptics

Testing & Code Quality: Jest (jest, @types/jest), ESLint, Prettier, GitHub Actions CI

Project Structure

anomaly-radar/
├── ARCHITECTURE.md                 # Detailed system architecture, SQLite schema, and data flow
├── README.md                       # Project overview and setup instructions
├── .github/workflows/ci.yml        # GitHub Actions CI (typecheck, lint, prettier, jest)
├── app/
│   ├── _layout.tsx                 # Root navigation stack and SQLite initialization
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Bottom tab bar (Radar, Report, Journal, Settings)
│   │   ├── index.tsx               # Main screen with search, filters, and FlatList
│   │   ├── report.tsx              # Field report form (Camera + GPS + Haptics)
│   │   ├── journal.tsx             # Personal observation log and saved bookmarks (SQLite)
│   │   └── settings.tsx            # Haptics toggle, sensor permissions, and cache controls
│   └── anomaly/[id].tsx            # Dynamic detail screen for a selected anomaly
├── components/                     # Reusable UI components (AnomalyCard, CategoryFilter, etc.)
├── database/                       # SQLite connection and three-table schema (schema.ts, db.ts)
├── services/                       # External API clients and distance calculation utilities
├── storage/                        # SQLite repository and caching logic (anomalyRepo.ts)
├── types/                          # Strict TypeScript interfaces (anomaly.ts)
└── __tests__/                      # Unit and component / E2E tests (Jest)


Setup and Running

1. Clone the Repository and Install Dependencies

git clone https://github.com/YOUR_USERNAME/anomaly-radar.git
cd anomaly-radar
npm install


2. Development Run (Expo Go)

npx expo start


Scan the QR code with the Expo Go app on an Android or iOS device, or start an emulator/simulator (a for Android, i for iOS).

3. Build for Target Device

For final testing and installation on a target device outside Expo Go, create a standalone build using EAS Build or a local native build:

npx eas build --platform android --profile preview


Testing and Code Quality Checks

Automated tests and code style checks are configured locally and run automatically in GitHub Actions CI:

# TypeScript type checking
npx tsc --noEmit

# Static code analysis (ESLint)
npx eslint .

# Code formatting check (Prettier)
npx prettier --check .

# Run unit and component / E2E tests (Jest)
npm test


Git and GitHub Workflow

Branches: Keep main in a working, verified state. Develop new features or fixes in dedicated branches (e.g., feat/sqlite-schema, feat/second-api, feat/jest-tests).

Commit Format: Use clear, scoped commit messages, for example:

feat(db): add SQLite schema with three linked tables

fix(api): add SQLite cache fallback on network error

test: add Jest tests for filtering and Haversine distance

Pull Requests: Merge feature branches into main via Pull Request once CI checks pass and ARCHITECTURE.md is updated if needed.

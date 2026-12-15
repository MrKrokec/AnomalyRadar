# AnomalyRadar
AnomalyRadar 📡

Lovec na naravne anomalije in skrivnostne pojave – mobilna aplikacija, razvita v ogrodju React Native (Expo, TypeScript). Aplikacija združuje spremljanje resničnih globalnih naravnih dogodkov v realnem času iz dveh zunanjih javnih API-jev, relacijsko lokalno bazo podatkov SQLite s predpomnjenjem ter strojne senzorje mobilne naprave za terensko dokumentiranje opažanj.

Ključne funkcionalnosti

Radar globalnih anomalij: Prikaz aktivnih naravnih pojavov (vulkanski izbruhi, ekstremne nevihte, požari, premiki morskega ledu ipd.) prek NASA EONET API v3 z iskanjem v realnem času, filtri po kategorijah in osveževanjem seznama (Pull-to-Refresh).

Podrobnosti in okoljski podatki: Izračun zračne razdalje (Haversinova formula) od trenutne GPS-lokacije uporabnika do pojava ter pridobivanje lokalnih vremenskih/okoljskih razmer na koordinatah dogodka prek drugega zunanjega vira (Open-Meteo API).

Terenski dnevnik s senzorji: Ustvarjanje lastnih zapisov opažanj z zajemom fotografije prek kamere ali galerije (expo-image-picker), samodejnim branjem GPS-koordinat (expo-location) in haptičnim odzivom (expo-haptics).

Lokalna relacijska baza (SQLite) in delo brez interneta: Vsi predpomnjeni dogodki, zaznamki priljubljenih anomalij ter terenska opažanja se hranijo v treh povezanih tabelah (cached_events, bookmarks, field_reports) prek expo-sqlite, kar omogoča nemoteno delovanje tudi brez omrežne povezave.

Tehnološki sklad

Ogrodje in jezik: React Native, Expo SDK, Expo Router, TypeScript

Lokalna baza podatkov: expo-sqlite (3 relacijsko povezane tabele s tujimi ključi)

Zunanji javni API-ji:

NASA EONET API v3 (globalni naravni dogodki)

Open-Meteo API (lokalne vremenske in okoljske razmere)

Strojni senzorji: expo-location, expo-image-picker, expo-haptics

Testiranje in kakovost kode: Jest (jest, @types/jest), ESLint, Prettier, GitHub Actions CI

Struktura projekta

anomaly-radar/
├── ARCHITECTURE.md                 # Podrobna sistemska arhitektura, shema SQLite in tok podatkov
├── README.md                       # Predstavitev projekta in navodila za zagon
├── .github/workflows/ci.yml        # GitHub Actions CI (typecheck, lint, prettier, jest)
├── app/
│   ├── _layout.tsx                 # Korenska navigacija in inicializacija SQLite baze
│   ├── (tabs)/
│   │   ├── _layout.tsx             # Spodnja navigacijska vrstica (Radar, Prijavi, Dnevnik, Nastavitve)
│   │   ├── index.tsx               # Glavni zaslon z iskalnikom, filtri in seznamom (FlatList)
│   │   ├── report.tsx              # Obrazec za terensko prijavo (Kamera + GPS + Haptika)
│   │   ├── journal.tsx             # Osebni dnevnik opažanj in shranjeni zaznamki (SQLite)
│   │   └── settings.tsx            # Nastavitve haptike, dovoljenj in predpomnilnika
│   └── anomaly/[id].tsx            # Dinamični zaslon podrobnosti posamezne anomalije
├── components/                     # Ponovno uporabne UI komponente (AnomalyCard, CategoryFilter ...)
├── database/                       # SQLite povezava in shema treh tabel (schema.ts, db.ts)
├── services/                       # Komunikacija z zunanjima API-jema in izračun razdalje
├── storage/                        # Repozitorij za delo s SQLite in predpomnjenjem (anomalyRepo.ts)
├── types/                          # Strogi TypeScript vmesniki (anomaly.ts)
└── __tests__/                      # Enotski in komponentni / E2E testi (Jest)


Namestitev in zagon

1. Kloniranje repozitorija in namestitev odvisnosti

git clone https://github.com/UPORABNIK/anomaly-radar.git
cd anomaly-radar
npm install


2. Razvojni zagon (Expo Go)

npx expo start


Skeniraj QR-kodo z aplikacijo Expo Go na napravi Android ali iOS oziroma zaženi simulator (a za Android, i za iOS).

3. Izdelava builda za ciljno napravo

Za končno namestitev na fizično napravo (izven razvojnega okolja Expo Go) uporabi EAS Build ali lokalni nativni build:

npx eas build --platform android --profile preview


Testiranje in preverjanje kakovosti kode

V projektu so nastavljeni avtomatizirani testi in orodja za enoten slog kode, ki se samodejno izvajajo tudi v GitHub Actions CI:

# Preverjanje TypeScript tipov
npx tsc --noEmit

# Statična analiza kode (ESLint)
npx eslint .

# Preverjanje oblikovanja kode (Prettier)
npx prettier --check .

# Zagon enotskih in komponentnih testov (Jest)
npm test


Pravila dela z Gitom in GitHubom

Veje (Branches): Glavna veja main vedno vsebuje delujočo kodo. Razvoj novih funkcionalnosti poteka v ločenih vejah (npr. feat/sqlite-schema, feat/second-api, feat/jest-tests).

Oblika commitov: Uporabljamo strukturirane zapise, npr.:

feat(db): dodana SQLite shema s tremi povezanimi tabelami

fix(api): dodan fallback na predpomnilnik ob napaki omrežja

test: dodani Jest testi za filtriranje in Haversinov izračun

Pull Requesti: Združevanje v main poteka prek Pull Requesta po uspešno opravljenem CI preverjanju.

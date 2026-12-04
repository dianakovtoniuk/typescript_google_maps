# Google Maps TypeScript

A TypeScript app that renders a Google Map with markers for a randomly generated user and company. Clicking a marker opens an info window.

## Setup

```bash
npm install
cp .env.example .env
```

Add your Google Maps API key to `.env`:

```env
VITE_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

## Scripts

- `npm run dev` starts the dev server
- `npm run build` type-checks and builds for production
- `npm run preview` previews the production build

## How it works

`CustomMap` wraps the Google Maps API and exposes `addMarker`, which accepts any object implementing the `Mappable` interface (`location` and `markerContent()`). `User` and `Company` generate random data with Faker and implement this interface.

## Stack

TypeScript, Vite, Google Maps JavaScript API, Faker

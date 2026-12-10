# FINDIT AI — The Lost & Found Detective

An AI-powered Lost & Found platform built with **React, TypeScript, Tailwind CSS, Firebase (Auth, Firestore, Storage, Functions, Hosting), Google Gemini API, and Google Maps Platform**.

## Features

- **Landing Page & Public Listings**: Responsive dark-navy & electric-cyan/purple glassmorphic UI with privacy-preserving public listings (exact coordinates, private clues, and contact details are never exposed).
- **Lost & Found Reporting**: 9-field validated reporting form with image upload preview (JPEG/PNG/WebP/GIF, max 5 MB), 10 item categories, public & private identifying details, date/time, and interactive map location picker.
- **AI Matching Engine**: Multi-factor matching across visual attributes, descriptions, categories, timestamps, and Haversine geographic distance. Supports server-side **Google Gemini API** (`functions/src/index.ts`) with a clearly labelled **Demo Fallback Engine** when credentials are absent.
- **AI Ownership Verification & 10-Step Agentic Workflow**: Generates targeted ownership questions, evaluates answers privately, requires mutual user consent before revealing contact info, and tracks recovery through `RESOLVED`.
- **User & Admin Dashboards**: Analytics, search/filters, notifications, activity audit logs, and strict role-based access control (`ProtectedRoute` + `firestore.rules`).

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server (runs immediately in clearly labelled **Demo Fallback Mode**):
   ```bash
   npm run dev
   ```
3. Run tests and typecheck:
   ```bash
   npm run lint
   npm test
   npm run build
   ```

## Enabling Live Google Services

1. Copy `.env.example` to `.env` and populate your **Firebase Web App** credentials (`VITE_FIREBASE_*`) and **Google Maps** key (`VITE_GOOGLE_MAPS_API_KEY`, restricted by HTTP referrer).
2. Configure `GEMINI_API_KEY` **only on the backend** (`functions/.env` or Firebase Secret Manager) — never in `VITE_*` variables.
3. Deploy Firestore rules, Storage rules, Cloud Functions, and Hosting:
   ```bash
   npm run build
   firebase deploy
   ```

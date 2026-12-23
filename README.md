# LA TAVOLA VERDE — Italian Kitchen Management System

A web-based Italian restaurant kitchen management system for the Basic Office Programs final exam.

## Features
- 20 Italian menu items with online food photos and one-portion recipes.
- Cloud Firestore collections: menuItems, stock, orders and stockMovements.
- Order workflow: New → Preparing → Ready.
- Stock is deducted in a Firestore transaction when an order first enters Preparing.
- The transaction checks every ingredient before changing any quantity; insufficient stock blocks preparation.
- stockDeducted prevents a second deduction for the same order.
- Supplier deliveries increase stock and create stock movement records.
- Dashboard, low-stock alerts and reports.

## Firebase setup
1. Create a Firebase project. Include your GitHub username in the project name if required by your teacher.
2. Add a Web App in Firebase Project settings and copy its configuration into firebase-config.js.
3. Create a Cloud Firestore database.
4. Publish firestore.rules for a classroom demonstration only.
5. Open the website and press Set up demo data once.

Security warning: the included rules allow public read/write and are only for a controlled classroom demo. Never use them with real customer or business data. Use Firebase Authentication and role-based rules for production.

## GitHub Pages
Repository Settings → Pages → Deploy from a branch → main → /(root) → Save.

## Required evidence screenshots
Capture real screenshots from your Firebase Console:
1. menuItems collection with one document opened.
2. stock document before preparing an order.
3. the same stock document after preparing the order and seeing the quantity decrease.
Do not fabricate screenshots. The Firebase project owner must capture these.

Firebase configuration is intentionally blank until the account owner supplies their Web App config. Never publish Firebase service-account private keys.
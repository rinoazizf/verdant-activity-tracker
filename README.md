# Verdant — Personal Activity Tracker

A calm, sage-themed personal activity tracker dashboard with KPI cards, interactive charts, a sortable/searchable activity log, a drag-and-drop Kanban board, insights, and date filters.

## Live Site

Hosted via GitHub Pages: `https://rinoazizf.github.io/verdant-activity-tracker/`

## Features

- **KPI Cards**: Completed count (with sparkline), To Do & Active count (with overdue badge), Completion Rate progress bar, and Focus Time Logged with streak counter.
- **Interactive Charts**: Daily stacked bar chart, clickable category donut chart, and December consistency heatmap.
- **4 Views**: Overview, Activity Log, To-Do Board (Kanban with drag-and-drop), and Insights.
- **Date Filtering**: Presets (`Today`, `7D`, `30D`, `Dec 2026`, `All`) plus custom date ranges.
- **Light & Dark Sage Themes**: Toggle seamlessly from the top header.
- **Local Storage + CSV Export**: Data persists per browser in `localStorage` with Undo toasts and CSV export.

## Cloud Sync (Firebase Firestore)

Click the **Local / Sync** button in the top header to connect a free Firebase project for real-time cross-device sync (secured by Google Sign-In and per-user Firestore rules):

1. Create a free project at `https://console.firebase.google.com`.
2. Enable **Authentication → Google Sign-In**, and add `rinoazizf.github.io` under **Authorized domains**.
3. Create a **Firestore Database** and publish the per-user rules shown inside the dashboard's **Cloud Sync** modal.
4. Register a **Web app (`</>`)**, copy the `firebaseConfig` snippet, paste it into the dashboard, and click **Save & Connect**.
5. Click **Copy Phone Setup Link** to configure your phone or second device in one tap, then sign in with the same Google account.

Manual **Export JSON / Import JSON** backup buttons are also included inside the Cloud Sync modal.

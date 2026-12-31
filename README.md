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

## Optional Cloud Sync

Right now data is stored locally in each device's browser. To sync activities across phone and laptop, Firebase Firestore (or Supabase) can be connected on top of this static site.

# Feature Design: Web Match Leave Guard (`beforeunload`)

> Status: **Proposed / Backlog** (consider later)

## Summary
Add a browser `beforeunload` confirmation prompt on Flutter Web while a live PvP match is active, preventing players from accidentally losing their match by clicking the browser Back button or closing/refreshing the tab.

## User Problem
Because the game runs as a single-URL Web app (`/`), in-game screens do not push browser history entries. Pressing the browser Back button (or closing/refreshing the tab) during an active PvP match immediately leaves the app and drops the player from the live room.

## Goals
- Warn Web players before leaving/reloading the page while a live PvP match is in progress.
- Keep the guard strictly scoped to active matches (no prompt on Sign-In, Home, Account, or after a match ends).

## Non-Goals
- No backend or Socket.IO protocol changes.
- No custom in-page modal when the browser closes/navigates away via browser chrome (browsers enforce native `beforeunload` dialogs).

## Existing System Touchpoints

| Area | Change |
|---|---|
| Frontend | Attach/detach a Web-only `window.onbeforeunload` listener (guarded by `kIsWeb` / conditional import) during active `PvpScreen` / `OnlineGameScreen` match state |
| Backend | None |

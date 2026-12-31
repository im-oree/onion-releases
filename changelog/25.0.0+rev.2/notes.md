---
version: 25.0.0+rev.2
date: 2026-12-31
title: Windows error message fix
---

Stops the error message that kept coming back on Windows, even with Onion closed.

## Fixed

- Windows no longer shows "A JavaScript error occurred in the main process" every few hours. Onion's own background update check caused it. Your projects were never affected.
- Updates now arrive on Windows while Onion is closed, as they already did on Mac.
- Uninstalling Onion on Windows now also removes its background update check.

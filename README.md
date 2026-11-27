# Greenhouse — Android Journaling & Virtual Garden App

> **Note:** Full source code resides in a private DigiPen academic team repository. This repository serves as a systems and design showcase for my individual contributions.

## Overview
**Greenhouse** is an Android C++ application (built and tested via a desktop development workflow) that turns daily journaling into an interactive progression loop, rewarding consistent entries with currency to unlock and customize a personal virtual garden.

* **Role:** Systems & Economy Designer / C++ Developer
* **Tech Stack:** C++, `nlohmann/json`, Git, Android (Desktop build workflow)

---

## Key Systems Owned

### 1. In-App Shop & Economy System
* **Purchase & Currency Validation:** Designed and implemented the shop transaction flow to verify player currency balances before unlocking items, preventing negative balances or invalid purchases.
* **Owned-Item Verification:** Built inventory state checks to track unlocked items, block duplicate purchases, and persist ownership reliably across sessions.

### 2. Drag-and-Drop Garden Customization
* **Interactive Placement System:** Implemented drag-and-drop mechanics allowing players to freely position, rearrange, and customize owned cosmetic items within their greenhouse space.

---

## Screenshots / UI Showcase

### 1. Drag-and-Drop Garden Placement
*Arranging unlocked cosmetics onto the garden grid with real-time state updates.*

<img width="800" height="1777" alt="Drag and drop gif" src="https://github.com/user-attachments/assets/d6a2ea80-36ca-4012-9af0-29a5341287b6" />

### 2. Shop Currency & Item Verification
*Validating currency balance and owned-item checks before confirming a shop purchase and saves count after restarting app.*

<img width="800" height="1777" alt="Currency verification gif" src="https://github.com/user-attachments/assets/6cb6cec7-3927-41f3-b92c-ab023504c6c2" />

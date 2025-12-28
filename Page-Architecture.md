# Page Architecture

To ensure consistency and maintainability across the "Do It For The XP" application, all screens should utilize standardized page wrappers. This document defines the core `XpPage` component and its specialized variations.

## Core Component: `XpPage`
The base wrapper for all pages. It handles the `ion-page` structure, background application, header rendering, and loading states.

**Props:**
- `title`: string
- `headerIcon`: string (icon class)
- `headerClass`: string (default: `rpg-box icon-colors`)
- `bgClass`: string (default: ``)
- `hideHeader`: boolean
- `loading`: boolean
- `backButtonHref`: string

## Page Variations

### 1. XpRpgPage
The standard page for "Game Master" and setup screens.
- **Background**: defaults to `rpg-bg` (or specifc sub-theme like `bg-slide-dark`).
- **Header**: uses `xp-rpg-header` style (boxed, icon-colors).
- **Structure**:
  ```html
  <ion-page class="rpg-bg">
    <ion-header class="rpg-box icon-colors">...</ion-header>
    <ion-content>
       <XpLoading v-if="loading" />
       <slot v-else />
    </ion-content>
  </ion-page>
  ```

### 2. XpTabPage
A lightweight wrapper for pages that exist inside an `ion-tabs` layout. 
- **Header**: None (usually handled by the parent tabs page or specific tab needing transparency).
- **Content**: Pure `ion-content` or `ion-router-outlet`.
- **Navigation**: Relies on the parent `ion-tabs` bar for navigation.

### 3. XpPortalPage
The immersive hub for the player (Bounty Hunter).
- **Header**: Transparent / Hidden.
- **Top Overlay**: "User's Head" / Profile summary floating at the top.
- **Center**: Navigation FAB (Floating Action Button) for core actions.
- **Footer**: XP Bar and "Quick Draw" FAB.
- **Background**: Dynamic based on current world location.

### 4. XpDungeonCrawlerPage (TempleGrounds)
A specialized viewfinder page for exploration.
- **Header**: Custom "Temple" status bar (Health, Time, Keys).
- **View**: Canvas/Grid-based renderer for the dungeon.
- **Controls**: D-Pad or touch controls overlay.
- **Style**: Dark, immersive, minimal UI chrome.

## Implementation Roadmap
1. Standardize `XpPage` (Done).
2. Refactor existing generic pages to use `XpPage`.
3. Create dedicated components for `XpPortalPage` and `XpDungeonCrawlerPage` shells if they diverge significantly from `XpPage`.

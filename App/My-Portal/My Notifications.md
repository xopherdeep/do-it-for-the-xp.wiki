# My Notifications

## Overview
Heroes receive notifications for quest approvals, rejections, blood moons, level ups, and power events.

## Notification Indicators
* **Avatar Circle**: When the hero has unread notifications, a danger badge appears on the top right of the hero's avatar circle in the HUD (`XpFabUserHud`).
* **RPG Menu Item**: The Notifications item within the hero's action menu reflects the identical unread badge count.
* **Count Formatting**: Unread counts above 99 display as `99+`. If there are no unread notifications, no badge is displayed.

## Feed & Management
* Tapping the Notifications item opens the `XpNotifications` modal.
* The modal allows viewing notifications, following quest links, marking items as read, or clearing the history.

## OS & Background Delivery
* **Notification Channels (Android)**:
  * `battle-alerts`: High importance (sound and heads-up) for ambush alerts and beast encounters while away.
  * `chore-reminders`: Default importance for upcoming chore deadlines and due notices.
* **Background & Away Encounters**:
  * On leaving the application, the encounter clock calculates the exact timestamp for the next random encounter and pre-schedules an OS alert via Capacitor Local Notifications.
  * On return, pending alerts are cleared from the tray and the ambush triggers immediately. Overdue chore ambushes name both the beast and the chore.


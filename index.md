---
layout: default
title: Tab Sweep Privacy Policy
---

# Tab Sweep Privacy Policy

Effective date: 2026-12-11

Tab Sweep is a Chrome extension that closes, deduplicates and snoozes tabs by site. This policy explains what data it keeps and where.

## Summary

- All data stays on your computer.
- Tab Sweep does not collect personal data and does not send any data anywhere.
- Tab Sweep has no analytics, no tracking and no ads.

## Data the extension keeps

**Undo list.** When you close tabs, their URLs are kept in `chrome.storage.session` so that you can undo the close. Chrome discards this data when the browser exits.

**Snoozed list.** When you snooze a site, the URL and title of each snoozed tab are kept in `chrome.storage.local` on your computer. They stay there until you restore or delete the entry. This list is never synced.

**Statistics.** Statistics are daily counters in `chrome.storage.local` on your computer. Each counter holds only a date, a command, a site name and a number. Statistics never contain page URLs, paths or titles, and they are never synced. Days older than 365 days are deleted automatically. **Reset statistics** on the Statistics page deletes all statistics.

**Settings.** The "Only current window" setting is kept in `chrome.storage.local`.

## Site icons

The popup shows an icon next to each site. Chrome may load these icons from the sites themselves.

## Buy Me a Coffee links

The **Buy Me a Coffee** links in the popup and on the Statistics page are plain links. They open only when you click them. The extension loads no widget and sends no request to Buy Me a Coffee.

## Permissions

| Permission | What it is for |
| --- | --- |
| `tabs` | Read tab URLs and titles to group tabs by site and find duplicates; close tabs and reopen them for undo and restore. |
| `contextMenus` | The right-click menu with Tab Sweep commands. |
| `storage` | Keep the undo list, the snoozed list, statistics and settings locally on your computer. |
| `tabGroups` | Put restored snoozed tabs into a tab group named after the site. |

Tab Sweep has no host permissions, no content scripts and no remote code. It never touches incognito windows.

## Changes to this policy

If this policy changes, the new version will be published on this page with a new effective date.

## Contact

Questions about this policy: [https://github.com/meblacksun](https://github.com/meblacksun)

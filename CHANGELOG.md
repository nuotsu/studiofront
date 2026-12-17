# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.3.3] - 2026-12-17

- Right-click a project to copy its Studio or Manage URL, or an organization to copy its Manage URL.

## [0.3.2] - 2026-12-15

- Show organization logos from Sanity Manage in the sidebar, falling back to the project icon grid when there isn't one.
- Show project logos from Sanity Manage, falling back to the site favicon, then initials.
- Hover over an organization with a logo to see its project icons, with a subtle fade and zoom.

## [0.3.1] - 2026-11-19

- Add Sanity.io with orange accents, and refresh Sanity UI as Studio while preserving your saved selection.
- Switch themes and light, dark, or system appearance directly from the sidebar, with matching previews in Settings.
- Browse up to 20 recent documents from the dropdown, with document types and edit times.
- Use readable slugs when document titles and names are missing or blank, and underline document links on hover.
- Align sidebar and search headers and refine borders and search focus styling.

## [0.3.0] - 2026-11-09

- Major UI refresh with a redesigned widget, organization sidebar, refreshed project cards, and clearer navigation.
- Pin, reorder, hide, and isolate organizations or date groups.
- Open Studios from their favicons, see plan names, and browse recent documents with draft and published indicators.
- Reorder pinned projects and hide or restore projects within organization cards.
- Press ? with an empty search or ⌘? anytime to open Keyboard Shortcuts.
- Reduce search, scrolling, and refresh work, with immediate typing feedback.
- Updated website and content editor dependencies.

## [0.2.2] - 2026-11-03

- Show matching Studio names first in a Studios group, with matching documents listed below.
- Show copyable organization IDs on Favorites and Studio search rows.

## [0.2.1] - 2026-10-28

- Faster search: results update on the first render after each keystroke, with less work per keystroke on large accounts
- Faster refresh: project details, datasets, and recent activity load through a sliding request window, so one slow project no longer holds up the rest
- Smoother popover: moving the selection, scrolling, and refreshing no longer redraw the whole popover
- Repeating a document search after a refresh shows current documents instead of results cached earlier in the session
- Sites without a favicon aren't re-requested every time their row scrolls into view
- Fix live presence avatars that could stop updating after the project list changed
- Fix a realtime presence connection that could stay open after the popover closed
- Fix a saved token staying unreadable until relaunch if the keychain was locked at login
- Fix teammate avatar colors changing on every launch
- Fix VoiceOver naming the wrong action on Settings shortcut recorders

## [0.2.0] - 2026-10-04

- Remove all licensing, trials, and subscription features — Studiofront is now completely free with unlimited projects
- Fix muddy Liquid Glass sticky-header blur on macOS 27
- Cut open-popover jank from presence, scroll, and search
- Fix live presence avatars stuck on memoized list rows

## [0.1.2] - 2026-08-28

- Add License to the menu bar icon context menu, with trial days left or Upgrade
- Always run live document search even when local titles already match, and treat hyphens like spaces
- Add an Animate popover setting in General
- Cache theme snapshots, menu-bar glyphs, and favicon peeks, and skip no-op presence writes

## [0.1.1] - 2026-08-26

- Reveal favorite ⌘1–9 overlays on project avatars after holding ⌘ for 0.3s
- Enlarge project avatars and live presence avatars
- Match Studio button height to icon buttons and add per-segment press borders
- Fix the License "See all plans" link host to studiofront.nuotsu.dev

## [0.1.0] - 2026-08-25

- Add a 7-day unlimited trial, then a free plan capped at 3 projects across 3 organizations
- Add Settings → License with Lemon Squeezy checkout ($10/mo or $84/yr) and license-key activation
- Add popover upgrade entry points and lock icons on projects and orgs over the free cap
- Enforce entitlement before opening a Studio or document
- Keep a validated license unlocked for 72 hours when Lemon Squeezy is unreachable
- Disable favoriting and clear favorites when the trial ends or entitlement drops to free

## [0.0.8] - 2026-08-21

- Show schema type chips in document search
- Show a result count while searching
- Keep mixed project + document matches after reopening the popover
- Skip Favorites pinning / ⌘1–9 while searching
- Hide Vercel deployment-target and webhook-deploy documents from search results
- Expand the Group by pill's click target without changing its appearance

## [0.0.7] - 2026-08-19

- Add document search to the popover, with matches split into dedicated rows and a configurable Open Document shortcut (default ⌘↩)
- Make project name and favicon clicks open Studio, and document rows open the matched document
- Improve popover performance on large Sanity accounts (memoized list derivation, tiered document search, capped presence fan-out, parallel ETag-based refresh)
- Restore native Liquid Glass Settings sidebar and keep it always visible
- Use a single progressive blur at the top of the Liquid Glass project list, with sticky org headers in front of it and more top breathing room

## [0.0.6] - 2026-08-17

- Add Studio URL preference to choose external vs. Sanity-hosted Studio, with a dropdown for projects with multiple registered Studio apps
- Add collaborator name tooltips on hover in the avatar stack
- Redesign the Settings window with a floating sidebar and inset traffic lights, replacing the split-view sidebar
- Add a "Hide scrollbar" preference
- Replace the Manage button's gearshape icon with a custom Sanity-style icon
- Fix avatar tooltip clipping under a pinned section header

## [0.0.5] - 2026-08-17

- Fix Settings window opening more than once

## [0.0.4] - 2026-08-17

- Scope starred projects and pinned orgs to the signed-in Sanity account, fixing favorites leaking between accounts that share a project id
- Fix star icon not updating to gold when toggling a favorite
- Fix Personal Token guidance to point to the correct docs anchor and explain sanity login / sanity debug --secrets
- Fix Settings sidebar toggle not doing anything
- Rename "Presence" setting to "Editor Avatars" with clearer option captions

## [0.0.3] - 2026-08-13

- Add configurable ⌘/ shortcut to cycle Group by
- Enable Show in Dock by default for new installations
- Fix perf/correctness bugs: O(n²) row rendering, blocking disk I/O, stale-refresh race, favicon negative-cache bug, leaked presence continuations

## [0.0.2] - 2026-08-11

- Add Launch at Login toggle
- Add About settings pane with version, links, and Check for Updates
- Make the favorite-toggle keyboard shortcut configurable
- Show favorite jump legends and fix a jump-ordering bug that could select the wrong project
- Give the DMG installer a real app icon and drag-to-Applications arrow

## [0.0.1] - 2026-08-10

Initial release.

- Menu bar popover for switching between Sanity Studios across client organizations
- Account settings with Sanity CLI token detection and manual token entry fallback
- Live presence indicators for other editors active in a project, with the ability to jump to the document they're viewing
- Liquid Glass appearance, with light/dark and settings polish
- Sparkle-based auto-update support

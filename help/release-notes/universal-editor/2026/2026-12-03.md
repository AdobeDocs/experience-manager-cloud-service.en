---
title: Universal Editor 2026.12.03 Release Notes
description: These are the release notes for the 2026.11.26 release of the Universal Editor.
feature: Release Information
role: Admin
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Universal Editor 2026.12.03 Release Notes {#release-notes}

These are the release notes for the 3 December 2026 release of the Universal Editor.

>[!TIP]
>
>If you wish to test **upcoming** Universal Editor features before they are released, please see the [Universal Editor Preview Release Notes.](/help/release-notes/universal-editor/preview.md)

>[!TIP]
>
>For the current release notes for Adobe Experience Manager as a Cloud Service, please see [this page.](/help/release-notes/release-notes-cloud/release-notes-current.md)

## What's New {#what-is-new}

* The Universal Editor Service now supports [Multi Site Management (MSM) lock and unlock](/help/sites-cloud/authoring/universal-editor/authoring.md#inheritance) for pages and Content Fragments at the component and field level.
  * Details now report lock status and implicit lock changes from add, move, remove and patch can be undone.
* Content fragment validation now supports uniqueness checks.
* The properties renderer now supports editable grid lists behind a feature flag, which is disabled by default.

## Other Improvements {#other-improvements}

* Remote assets returned as plain delivery URLs now display correctly in the properties rail.
* A neutral notification now appears when content changes break MSM inheritance for a component.
* The **Open in Site Admin** action for Adaptive Forms and Form Fragments now opens the parent folder in Forms &amp; Documents instead of an invalid page in the Sites console.

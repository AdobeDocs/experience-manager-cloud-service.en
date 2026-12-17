---
title: Universal Editor 2026.12.10 Release Notes
description: These are the release notes for the 2026.12.10 release of the Universal Editor.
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

# Universal Editor 2026.12.10 Release Notes {#release-notes}

These are the release notes for the 10 December 2026 release of the Universal Editor.

>[!TIP]
>
>If you wish to test **upcoming** Universal Editor features before they are released, please see the [Universal Editor Preview Release Notes.](/help/release-notes/universal-editor/preview.md)

>[!TIP]
>
>For the current release notes for Adobe Experience Manager as a Cloud Service, please see [this page.](/help/release-notes/release-notes-cloud/release-notes-current.md)

## What's New {#what-is-new}

* Select fields can now load their options from a remote data source.
  * They show a loading state while options load and a load error no longer clears the stored value.
* The new renderers announced behind feature toggles in [the 2026.10.01 release](/help/release-notes/universal-editor/2026/2026-10-01.md) have been activated for all users in this release.
  * [`reference`](/help/implementing/universal-editor/field-types.md#reference) (FT_SITES-51117)
  * [`aem-content`](/help/implementing/universal-editor/field-types.md#aem-content) (FT_SITES-51114)
  * [`aem-content-fragment`](/help/implementing/universal-editor/field-types.md#content-fragment) (FT_SITES-51115)
  * [`aem-experience-fragment`](/help/implementing/universal-editor/field-types.md#experience-fragment) (FT_SITES-51116)

## Other Improvements {#other-improvements}

* Three issues in the properties panel rich text editor are fixed.
  * Nested spans keep their styles, such as font family and size, instead of being flattened.
  * Colored links keep their color.
  * Plain-text paste now turns blank lines into paragraphs and single line breaks into line breaks.

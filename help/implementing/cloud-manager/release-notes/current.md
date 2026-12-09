---
title: Release Notes for Cloud Manager 2026.12.0
description: Learn about the release of Cloud Manager 2026.12.0 in Adobe Experience Manager as a Cloud Service.
feature: Release Information
role: Admin
exl-id: 24d9fc6f-462d-417b-a728-c18157b23bbe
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
# Release notes for Cloud Manager 2026.12.0 in Adobe Experience Manager as a Cloud Service {#release-notes}

Learn about the release of Cloud Manager 2026.12.0 in AEM (Adobe Experience Manager) as a Cloud Service.

See also the [current release notes for Adobe Experience Manager as a Cloud Service](/help/release-notes/release-notes-cloud/release-notes-current.md).

## Release dates {#release-date}

The release date for Cloud Manager 2026.12.0 in AEM as a Cloud Service is Thursday, December 3, 2026. 

The next planned release is Thursday, January 21, 2027. <!-- https://wiki.corp.adobe.com/pages/viewpage.action?pageId=4154320153&spaceKey=DMSArchitecture&title=KT%2BCloud%2BManager%2B2026.12.0%2BRelease -->


## New features - Cloud Manager {#cloud-manager-whats-new}

There are no new features in this month's Cloud Manager release.

<!--
* **GitHub Apps for EDS sites**  
    Cloud Manager now exposes an option for managing GitHub App connections on provisioned Edge Delivery Services (EDS) sites. This option allows teams and automation tools to configure GitHub App integrations programmatically, rather than through manual setup for each site. (CMGR-78197) new doc needed
-->

## Beta programs {#private-beta-program}

To obtain access to upcoming features before their general release, you can participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain defects and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support the beta releases. Customers use beta releases at their own risk; do not rely on beta release functionality, performance, or accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

See also [AEM Beta programs](/help/release-notes/release-notes-cloud/release-notes-current.md#aem-beta-programs)

The following beta program opportunity is currently available:

### Edge Delivery Services with AEM Authoring and flexible publish tier configuration {#eds-with-aem-authoring}

Cloud Manager introduces two capabilities designed to support current delivery architectures.

* **Edge Delivery Services with AEM Authoring**
You can now deliver sites using Edge Delivery Services while continuing to author content in AEM Author mode. Depending on your workflow preferences, you can choose from the following authoring approaches:

    * Document-based authoring
    * AEM-based authoring

For more information, see [Create Edge Delivery site in Cloud Manager](/help/implementing/cloud-manager/edge-delivery/create-edge-delivery-site.md#one-click-edge-delivery-site).

* **Flexible publish tier configuration**

Cloud Manager now lets you configure whether a publish tier is required for your program. This flexibility lets you configure environments that better match your chosen delivery architecture.

For more information, see [Flexible Publish Tier (Beta)](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md#flexible-publish-tier).

To join the beta, email [grp-beta_xwalk-publish_config@adobe.com](mailto:grp-beta_xwalk-publish_config@adobe.com) with your Adobe Organization ID and Program ID.


## Bug fixes {#bug-fixes}

* Adobe-managed (DV) certificate renewals failed and expired on the CDN. A maintenance job processed renewals in a single transaction, so one problematic certificate caused the entire batch to fail — meaning successfully renewed certificates were never saved and later expired on the CDN. Each certificate is now processed independently, so one failure no longer affects the others and renewed certificates are reliably persisted. (CMGR-81251)
* Stopping a scheduled production deployment returned an error. Cancelling a production deployment at the Schedule step failed with an HTTP 500 error, because the cancel command was misinterpreted internally. Stopping a scheduled production deployment now works correctly. (CMGR-82228)
* Pipeline execution details did not open beyond the first page of results. Opening the execution details for a pipeline that fell outside the current pagination window redirected incorrectly and failed to load. The selected pipeline is now loaded and execution details open reliably regardless of how many pipelines a program has. (CMGR-82574)
* Git pushes larger than 1 MB failed through the Git proxy. A Git push whose pack exceeded roughly 1 MB failed because an HTTP header was forwarded incorrectly upstream. Large pushes now complete successfully through the Cloud Manager Git proxy. (CMGR-82704)
* Access token name errors were not shown when creating or renaming tokens. When creating or renaming a repository access token, errors such as a name already in use or a reserved name were not surfaced in the UI, leaving users without feedback. These validation messages are now displayed correctly. (CMGR-81582)
* Deleting network infrastructure now respects the Network Infrastructure Manage permission. The option to delete network infrastructure was not available to users who held the Network Infrastructure Manage permission. The delete action is now correctly enabled for that permission. (CMGR-82249)
* Production hibernation confirmation blocks environment identification and deletion. A confirmation step related to production hibernation prevents an environment from being correctly identified and deleted during environment cleanup. The confirmation flow has been fixed so these environments can be identified and removed as expected. (CMGR-82447)
* Git vendor rate limiting now returns a clear 429 instead of a server error. When an external Git vendor rate-limited Cloud Manager during Bring Your Own Git operations for Edge Delivery Services, the response was surfaced as a generic 500 server error. Cloud Manager now returns a 429 "too many requests" response, making the cause clear and allowing clients to retry appropriately. (CMGR-75969)

<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


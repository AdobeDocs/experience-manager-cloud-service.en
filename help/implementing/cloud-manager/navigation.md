---
title: Navigate the Cloud Manager UI
description: Learn how the Cloud Manager UI is organized and how to navigate to manage your programs and environments.
exl-id: 3f3d7631-2bc9-440b-9888-50f6529bcd42
solution: Experience Manager
feature: Cloud Manager, Developing
role: Admin, Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a01bfd36-4ab8-4bf8-9dc0-5b45b890552e
    internal-label: APIs
subfeature_v2:
  - id: d9eb3b3e-9447-4ed4-bf4a-96c7b245cb27
    internal-label: Cloud Manager APIs
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Navigate the Cloud Manager UI {#navigation}

Understand how the Cloud Manager UI is organized and how to navigate to manage your programs and environments.


The Cloud Manager UI is primarily composed of two graphical interfaces:

* [The My Programs console](#my-programs-console) is where you can view and manage all of your programs.
* [The Program Overview window](#program-overview) is where you can see the detail of and manage an individual program.

>[!TIP]
>
>See the [onboarding documentation journey](/help/journey-onboarding/overview.md) for a complete overview of how to get started quickly with AEM as a Cloud Service using Cloud Manager.


## AI Assistant in AEM

<!-- 12/02/2026 REDIRECTS NOW TO [AI in AEM as a Cloud Service](/help/ai-in-aem/overview.md) -->

For customers who have [completed pre-requisite criteria](/help/implementing/cloud-manager/ai-assistant-in-aem.md#get-access), AI Assistant in AEM is available to users of their organization. See [AI Assistant in AEM](/help/implementing/cloud-manager/ai-assistant-in-aem.md).


## My Programs Console {#my-programs-console}

When you log into Cloud Manager at [my.cloudmanager.adobe.com](https://my.cloudmanager.adobe.com/) and select the appropriate organization, you arrive at the **My Programs** console.

![My Programs console](assets/my-programs-console.png)

The My Programs console provides an overview of all programs to which you have access in the selected organization. It consists of the following parts:

1. [Toolbars](#toolbars-my-programs-toolbars) for organization selection, alerts, and account settings
1. Tabs that let you toggle the current view of your programs.
   * **Home** view (default) that selects the **My Programs** view with an overview of all programs
   * **License** that accesses the [License Dashboard](/help/implementing/cloud-manager/license-dashboard.md).
   * Note that the tabs default to closed and can be revealed using the Show menu icon in the [Cloud Manager header](#cloud-manager-header).
1. [Statistics and call-to-action](#statistics) for an overview of your recent activity
1. [**My Programs** section](#my-programs-section) with an overview of all your programs
1. [Quick links](#quick-links-section) to access related resources easily.

>[!TIP]
>
>See [Programs and Program Types](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/program-types.md) for details on programs.

### Toolbars {#my-programs-toolbars}

There are two stacked toolbars. 

#### Experience Platform top navigation bar {#cloud-manager-header}

The first is the Experience Platform top navigation bar, which is persistent as you navigate Cloud Manager. It is an anchor that gives you access to settings and information that apply across Cloud Manager programs.

![Experience Platform top navigation bar](assets/experience-cloud-header.png)

* The Show menu icon (show or hide side menu) gives you access to a variety of tabs that can take you to specific parts of an individual program. Or, you can switch between the [License Dashboard](/help/implementing/cloud-manager/license-dashboard.md) and the **[My Programs](#my-programs-console)** console depending on the context.
* The Bell icon ([Notifications](/help/implementing/cloud-manager/notifications.md)) gives you access to notifications and announcements, among other things.

For more details on the Experience Platform top navigation bar, see the [Adobe Experience Platform UI guide](https://experienceleague.adobe.com/en/docs/experience-platform/landing/platform-ui/ui-guide#top-navigation-bar).

#### Program toolbar {#program-toolbar}

The program toolbar provides links to switch between Cloud Manager programs and actions appropriate to the context.

![Program toolbar](assets/program-toolbar.png)

1. The **My Programs** selector opens a drop-down where you can select other programs quickly or take context-appropriate actions such as creating a new program
1. The **Getting Started** link gives you access to the [onboarding documentation journey](/help/journey-onboarding/overview.md) to get you started quickly with Cloud Manager.
1. The action button offers context-appropriate actions such as adding a program.

### Statistics and call-to-action {#statistics}

The statistics and call-to-action section provides aggregate data for your organization. For example, if you have successfully set up your programs, statistics of your activities over the past 90 days are shown, including:

* Number of [deployments](/help/implementing/cloud-manager/deploy-code.md)
* Number of [code quality issues](/help/implementing/cloud-manager/code-quality-testing.md) identified
* Number of builds

If you are beginning the setup of your organization, there are tips on next steps or documentation resources.

### My Programs section {#my-programs-section}

The main content of the **My Programs** console is the list of programs in the **My Programs** section.

The **My Programs** section lists cards representing each program. Click a card to access the **Program Overview** page of the program for details about the program.

>[!NOTE]
>
>Depending on your privileges, you are unable to select certain programs.


To find the program you need more easily, use the sorting options.

![Sorting options](/help/implementing/cloud-manager/assets/my-programs-sorting.png)

* Sort by:
  * **Date Created** (default)
  * **Program Name**
  * **Status**
* Sort order down icon - Ascending (default) / Sort order up icon - Descending
* Classic grid view icon - Grid View (default)
* View list icon - List View

#### Program cards {#program-cards}

A card (or row in a table) represents every program, providing an overview of the program and quick links to take action.

![Program card](assets/program-card.png)

* Image associated with the Program, if configured. The image above is "WKND."
* Name assigned to the Program. The image above shows "SecurBank Sample" as the program name.
* Service type:
  * **Experience Manager Cloud** &mdash; for AEM as a Cloud Service programs 
  * **Experience Manager** &mdash; for [AMS (Adobe Managed Services) programs](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-manager/content/introduction)
* [Program type](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/program-types.md):
  * Sandbox
  * Production
* Status. In the image above, status is Ready with a check mark.
* Configured solutions. In the image above, Sites and Assets are the configured solutions.
* Creation date.

A production program is badged to show additional features you chose at the time you added it, such as the following:

* ![HIPAA badge](assets/hipaa.png) [HIPAA](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md#security)

* ![WAF-DDOS badge](assets/waf-ddos-protection.png) [WAF-DDOS Protection](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md#security)

* [99.99% SLA (Service Level Agreement)](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md#sla)

The information icon also gives quick access to additional information about the program (useful in list view).

![Information](assets/information-list-view.png)

The More icon gives you access to additional actions you can take on the program.

![Ellipsis button for programs](assets/program-ellipsis.png)

* Navigate to a particular Data icon [Environment](/help/implementing/cloud-manager/manage-environments.md) of the program
* Open the ![Program overview icon](/help/implementing/cloud-manager/assets/program-overview.svg) [Program Overview](#program-overview)
* Edit icon - [Edit the program](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/editing-programs.md#editing)
* Delete icon - [Delete a sandbox program](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/editing-programs.md#delete-sandbox-program)

>[!TIP]
>
>For more information about programs and adding and managing programs, see the following:
>
>* [Programs and Program Types](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/program-types.md)
>* [Create production programs](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-production-programs.md)
>* [Create sandbox programs](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/creating-sandbox-programs.md)


### Quick links section {#quick-links-section}

The quick links section gives you access to related, commonly used resources.

## Program overview page {#program-overview}

When a program is selected in the **[My Programs](#my-programs-console)** console, you are taken to the **Program Overview** page.

![Program overview](assets/program-overview.png)

The program overview gives you access to all details of a Cloud Manager program. Like the **My Programs** console, it is made of the following parts:

1. [Toolbars](#program-overview-toolbar) to move back to the My Programs console quickly, and to navigate the program.
1. [Tabs](#program-tabs) to switch between different aspects of the program.
1. A [call-to-action](#cta) based on the last actions of the program.
1. An [overview of the environments](#environments) of the program.
1. An [overview of the pipelines](#pipelines) of the program.
1. An [overview of the performance](#performance) of the program.
1. Links to [useful resources](#useful-resources).

### Toolbars {#program-overview-toolbar}

The toolbars for the program overview are similar to those of the [My Programs console](#my-programs-toolbars). Only the differences are illustrated here.

#### Cloud Manager header {#cloud-manager-header-2}

In the upper-left corner of the page is the Adobe Cloud Manager header. You can click the Side menu icon to show or hide the side menu of tabs to other areas of the application.

![Cloud Manager side menu](assets/cloud-manager-hamburger.png)

Click Adobe Cloud Manager to return to the main page.

#### Program toolbar {#program-toolbar-2}

The program toolbar provides access to switch to other programs quickly, and also provides access to context-appropriate actions, such as adding and editing the program.

![Program toolbar](assets/cloud-manager-program-toolbar.png)

The toolbar always shows the tab that you are currently on, even if you have hidden the tabs using the Show menu icon.

### Program tabs {#program-tabs}

Each program has numerous options and data associated with it. These options and data are organized into tabs to simplify program navigation. The tabs give you access to:

**Program**

* Modern grid view icon - Overview - The program overview as described in the current document.
* Bell icon - [Activity](/help/implementing/cloud-manager/configuring-pipelines/managing-pipelines.md#activity) - The history of pipeline runs of the program.
* Workflow icon - [Pipelines](/help/implementing/cloud-manager/configuring-pipelines/managing-pipelines.md#pipelines) - All pipelines configured for the program
* Folder icon - [Repositories](/help/implementing/cloud-manager/managing-code/managing-repositories.md) - All repositories configured for the program
* Graph pie icon - [Reports](/help/implementing/cloud-manager/reports/report-sla.md) - Metrics such as SLA data

**Services**

* Data icon - [Environments](/help/implementing/cloud-manager/manage-environments.md) - All environments configured for the program
* Web pages icon - [Edge Delivery Sites](/help/implementing/cloud-manager/edge-delivery/introduction-to-edge-delivery-services.md) - Manage Edge Delivery sites
* Settings icon - [Domain Settings](/help/implementing/cloud-manager/custom-domain-names/introduction.md) - Manage custom domain names for the program
* Lock closed icon - [SSL Certificates](/help/implementing/cloud-manager/managing-ssl-certifications/introduction-to-ssl-certificates.md) - Manage SSL certificates for the program
* Social network icon - [Domain Mappings](/help/implementing/cloud-manager/custom-domain-names/introduction.md) - Manage Domain Mappings 
* Task list icon - [`IP Allow Lists`](/help/implementing/cloud-manager/ip-allow-lists/introduction.md) - Define allowlists for certain IP addresses
* Box icon - [Content Sets](/help/implementing/developing/tools/content-copy.md) - Sets of content created for copy purposes
* History icon - [Copy Content Activity](/help/implementing/developing/tools/content-copy.md) - Content copy activities.
* Channel icon - [Network Infrastructures](/help/security/configuring-advanced-networking.md) - Manage advanced networking options for the program.

**Resources**

* Book icon - Learning Paths - Additional learning resources about Cloud Manager

By default, when you open a program you arrive on the **Overview** tab. The current tab is highlighted. Select another tab to show its details.

In the upper-left corner of the [Cloud Manager header](#cloud-manager-header-2), click the Show menu icon to show or hide the side menu of tabs.

### Call-to-action {#cta}

The call-to-action section gives you helpful information depending on the status of your program. For a new program, you see next steps and a reminder of a go-live date that was [set during program creation](/help/implementing/cloud-manager/getting-access-to-aem-in-cloud/editing-programs.md).

![Call-to-action for a new program](/help/implementing/cloud-manager/assets/info-banner-new-program.png)

For a live program, the status of your last deployment is shown with links for details and starting a new deployment.

![Call-to-action](/help/implementing/cloud-manager/assets/info-banner.png)

### Environments card {#environments}

The **Environments** card gives you an overview of your environments and links for quick actions.

The **Environments** card only lists three environments. Click the Workflow icon **Show All** to see all environments of the program.

See also [Manage Environments](/help/implementing/cloud-manager/manage-environments.md).

### Pipelines card {#pipelines}

The **Pipelines** card gives you an overview of your pipelines and links for quick actions.

The **Pipelines** card only lists three pipelines. Click Workflow icon **Show All** to see all pipelines of the program.

See also [Manage Pipelines](/help/implementing/cloud-manager/configuring-pipelines/managing-pipelines.md) for details on how to manage your pipelines.

### Performance card {#performance}

The **Performance** card gives an overview of the **[CDN Dashboard](/help/implementing/cloud-manager/cdn-performance.md)**.

![Performance card](/help/implementing/cloud-manager/assets/cdn-performance-dashboard.png)

### Useful resources {#useful-resources}

The **Useful Resources** section provides links to additional learning resources for Cloud Manager.

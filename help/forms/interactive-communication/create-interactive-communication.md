---
title: Create an Interactive Communication
description: Create personalized, data-driven communications. Explore key features, onboarding steps, and real-world use cases with guides and tutorials.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: c23145c9-078d-4b03-a8f4-2d835cdd1592
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---

# Create an Interactive Communication

>[!TIP]
>
>**Create an Interactive Communication with Adobe CX Enterprise Coworker using plain-language prompts, a brief, an enabled template, a PDF, or an image.** Describe the document you need, then refine the result through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=create-interactive-communication) to get started.


Interactive communication enables you to create, manage, and deliver personalized and interactive communications, including customer service, billing, onboarding documents, offer letters, account updates, and more. It is designed to support any scenario where dynamic, user-specific content enhances the communication experience across industries.

Imagine you need to send a bank statement, insurance policy, or utility bill to thousands of customers. Each one has the same layout but personalized data. Interactive Communication (IC) makes that possible efficiently.

![Find IC Docu](/help/forms/interactive-communication/assets/introduction.png)

Manually producing these documents can be time-consuming and often results in inconsistencies, especially when personalization and data integration are required. With the Interactive Communication Editor, users can streamline the process of creating Interactive communication. 

## Prerequisite

* [Ensure that the author is a member of the forms-users group](/help/forms/setup-forms-cloud-service.md#configure-users)

## Create an Interactive Communication

Choose from different scenarios to create an Interactive Communication, based on the level of reuse and data integration required:

+++ Create a Blank Interactive Communication

Creating a blank interactive communication allows you to start from scratch, ideal when you want full control over layout, structure, and logic.
Steps to follow:

1. Open your **Adobe Experience Manager (AEM) Forms as a Cloud Service instance**.
1. Navigate to **Forms > Forms & Documents**.
1. Click **Create > Interactive Communication**.

    ![Find IC Docu](/help/forms/interactive-communication/assets/comm.png)

1. In the creation screen, leave the **Template** field blank.

    ![Find IC Docu](/help/forms/interactive-communication/assets/create-ic-document.png)

1. Fill out other details like Title, Name, Author, etc.
1. Click **Create** to enter the Interactive Communication Editor UI and begin designing.
1. It opens the IC Editor, where you can begin designing your communication.
+++

+++ Create a Template-based Interactive Communication

Using a template helps speed up design by reusing consistent layout elements such as headers, footers, logos, or standard formatting.
Templates ensure brand consistency and save time for commonly used communication types. Perform the below steps:

1. Open AEM Forms as a Cloud Service instance.
1. Go to **Forms > Forms & Documents**, click **Create > Interactive Communication**.
1. In the creation form, **select** an enabled template from the picker.
1. Fill out other details like Title, Name, Author, etc.
1. Click **Create** to design your communication with the selected template structure.
1. It opens the IC Editor, where you can begin designing your communication.
+++

+++ Create a Data-Interacted Interactive Communication

Data-interacted communications automatically personalize content using backend data.
Ideal for statements, invoices, or notices where structure remains constant, but the data varies per recipient. Steps to follow:

1. Open AEM Forms as a Cloud Service instance.
1. Go to **Forms > Forms & Documents**, click **Create > Interactive Communication**.
1. In the **Form Data Model** field, link your predefined **FDM (Form Data Model)**.
1. Fill out other details like Title, Name, Author, etc.
1. Use **Data Model** inside the editor to bind fields to dynamic data (e.g., customer name, balance, account number).
1. Use **Content Areas, Subforms**, and **Fragments** to structure and repeat data where needed.
1. Preview using **PDF Preview** and finalize the communication for delivery.
1. It opens the IC Editor, where you can begin designing your communication.

![Find IC Docu](/help/forms/interactive-communication/assets/ic-ui.png)
+++

Start building Interactive Communications to streamline your workflows and deliver impactful, user-specific experiences.

## Next Steps

[Create an interactive communication Template](/help/forms/interactive-communication/create-interactive-communication-template.md)
[Create an interactive communication Fragment](/help/forms/interactive-communication/create-interactive-communication-fragment.md)

## See also

* [Review and Annotate an Interactive Communication](/help/forms/interactive-communication/howto/review-and-annotate-interactive-communication.md) — Collaborate with reviewers using positioned annotation pins on the IC canvas.
* [Compare Interactive Communication Versions](/help/forms/interactive-communication/howto/compare-interactive-communication-versions.md) — Inspect layout and content differences between two versions side by side.
* [Merge and Split Table Cells](/help/forms/interactive-communication/howto/merge-and-split-table-cells.md) — Create flexible table layouts by merging or splitting cells.
* [Move a Component to the Master Page](/help/forms/interactive-communication/howto/move-component-to-master-page.md) — Ensure consistent cross-page component placement.


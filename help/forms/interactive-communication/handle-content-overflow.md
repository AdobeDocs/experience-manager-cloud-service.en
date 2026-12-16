---
title: Content Overflow Handling in Interactive Communication Editor
description: Content Overflow Handling in Interactive Communication Editor enhances how text behaves within Flowed and Positioned layouts.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: f19abed5-34a1-4c26-9e92-e219da798dab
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
# Content Overflow Handling in Interactive Communication Editor

>[!TIP]
>
>**Make room for new Interactive Communication content with Adobe CX Enterprise Coworker using plain-language prompts.** Describe where to insert a section and which content to preserve, then refine the layout and page placement through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=handle-content-overflow) to get started.


## Introduction

The Content Overflow Handling feature in the Interactive Communication Editor enhances how text behaves within Flowed and Positioned layouts. It ensures smooth content continuity for flowed layouts and provides visual alerts for positioned layouts, giving authors better control and flexibility when designing communications.

![Find IC Doc](/help/forms/interactive-communication/assets/content-overflow.png)

## How to Use Content Overflow Handling in Interactive Communication Editor

1. Open the Interactive Communication Editor
Open your communication in the IC Editor to begin editing the layout and content.

1. Select the Layout Type
Choose the desired layout for your subform, Flowed or Positioned based on how you want content to behave.

1. For Flowed Layouts

    1. Ensure the parent subform hierarchy is set to Flowed.

    1. In the Properties panel, enable the Allow page breaks within content option (visible only if the parent subform's "Allow page breaks" is enabled).

    1. Add or paste text, when content exceeds one page, it automatically continues on the next page.

1. For Positioned Layouts

    1. Add or edit text within a fixed container.

    1. If the content exceeds the container height, a red border appears at the bottom to indicate overflow.

    1. Manually resize the container to accommodate the extra content.

1. Preview the Communication
Use the PDF Preview option to verify how the content flows or overflows across pages for both layout types.

## Key Capabilities

### Flowed Layout

- **New Option:**
Adds a property **allow page breaks** within content to control overflow behavior. This option is visible only when the parent subform is set to Flowed and it's **Allow page breaks** property is enabled.

- **Automatic Page Continuation:**
When content exceeds the available space, a new page is automatically created, and editing continues seamlessly.

- **Copy-Paste Support:**
Large text pasted into the editor automatically flows across pages, maintaining layout consistency.

### Positioned Layout

- **Overflow Indicator:**
When content exceeds the container (subform or page), the text editor expands for editing, but the element height stays fixed.

- **Visual Alert:**
A red border appears at the bottom of the container to indicate overflow.

- **Manual Adjustment:**
Authors manually resize the container to fit additional content.

>[!NOTE]
>
> This feature requires the entire parent hierarchy (such as subforms) to be set to Flowed. If any parent subform in the hierarchy is Positioned, the **Allow page breaks** within content option will not work as expected.

## Benefits

- Improves content authoring efficiency and control.

- Maintains consistent layout and readability across pages.

- Helps identify overflow quickly through visual indicators.

- Enhances communication design flexibility for both layout types.


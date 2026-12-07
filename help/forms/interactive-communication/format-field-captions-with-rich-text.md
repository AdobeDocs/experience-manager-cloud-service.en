---
title: Format Field Captions with Rich Text in AEM Forms
description: "Learn how to format field captions with rich text in AEM Forms Interactive Communication Editor, emphasize words, and style captions and values separately."
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
---

# Format field captions with rich text in AEM Forms

>[!TIP]
>
>**Format field captions with Adobe CX Enterprise Coworker using plain-language prompts.** Describe the caption text and font styles you need in your Interactive Communication, then refine the result through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=format-field-captions-with-rich-text) to get started.

Rich-text caption formatting in the Adobe Experience Manager (AEM) Forms Interactive Communication Editor lets you style an entire field label or selected words independently of the field value. A caption identifies the information a field contains, such as an account number or a payment amount. The field value is the corresponding information, which can be entered directly or supplied through [data binding](/help/forms/interactive-communication/configure-data-binding.md).

For example:

- In a payment notice, a bold **Amount due** caption distinguishes the label from a payment amount displayed in regular text.
- In the caption Contact number *(optional)*, italic styling distinguishes *(optional)* from the label, while Contact number and the field value remain in regular text.

You can edit captions directly on the canvas and use the **[!UICONTROL Typography]** controls to format an entire caption or selected words. Caption and value formatting are independent, so you can emphasize a label without applying the same style to its value.

This article explains how to edit a caption, format selected caption text, style captions and values separately, and check the saved result in a PDF preview.

## Prerequisites

Before editing a caption, ensure that the following prerequisites are met:

- Access to the AEM Forms Interactive Communication Editor and permission to edit the communication.
- An existing communication containing a field with a caption. The steps below use a [Text Field](/help/forms/interactive-communication/text-field.md) example.
- A field whose caption is not protected by a content lock. See [Template Lock in Interactive Communication Editor](/help/forms/interactive-communication/enable-template-lock.md) for details.

## Edit a field caption

Caption rich text is supported for **[!UICONTROL Text Field]**, **[!UICONTROL Numeric Field]**, **[!UICONTROL Date Field]**, **[!UICONTROL Date/Time Field]**, **[!UICONTROL Check Box]**, **[!UICONTROL Radio Button]**, **[!UICONTROL Drop Down]**, and **[!UICONTROL Image Field]** components. The following steps use a **[!UICONTROL Text Field]**.

1. Open the communication and select the **[!UICONTROL Design]** tab.
1. Double-click the field caption on the canvas. The properties panel identifies the target as **[!UICONTROL Caption]**, and the caption text is selected for editing.
1. Enter the caption text, for example, `Account Holder Name`. Typing while the entire caption is selected replaces it.
1. Click outside the caption to finish editing.

## Format selected caption text

Select the caption text you want to emphasize before applying typography:

1. Double-click the caption to enter editing mode.
1. Select the word or phrase you want to format. To format the entire caption, keep the initial full-text selection.
1. Expand **[!UICONTROL Typography]** in the properties panel.
1. Choose the formatting for the selection, such as font family, font variation, font size, bold, italic, underline, strikethrough, or font color.

   ![Account Holder selected for bold formatting within the Account Holder Name caption, with the Caption target active.](/help/forms/interactive-communication/assets/rich-text-caption-typography.png)

   >[!NOTE]
   >
   >**a. Selected caption text:** Only `Account Holder` is selected, so formatting applies to those words and leaves `Name` unchanged.
   >
   >**b. Caption target:** The **[!UICONTROL Caption]** indicator confirms that the typography controls apply to the caption rather than the field value.
   >
   >**c. Bold:** Applies bold formatting to the selected caption text.
   >
   >**d. Font color:** Opens the color picker to change the selected text's color.

1. Click outside the caption to finish editing, and inspect the result on the canvas.

Use a font size that fits the caption area, and check the layout after changing it.

For custom-font setup, see [Add Custom Fonts to Interactive Communication Editor](/help/forms/interactive-communication/add-custom-fonts.md).

## Format captions and values independently

For a field with separate caption and value areas, target the area you want to format before using **[!UICONTROL Typography]**. The steps below use a **[!UICONTROL Text Field]**.

1. Double-click the caption area. Confirm that the properties panel shows **[!UICONTROL Caption]**, then apply the caption formatting.
1. Click outside the caption to finish editing.
1. Double-click the value area. Confirm that the properties panel shows **[!UICONTROL Value]**, then use **[!UICONTROL Typography]** to style the value.

   ![Text Value in italic with the Value target active and the caption's separate formatting preserved.](/help/forms/interactive-communication/assets/rich-text-caption-value-target.png)

   >[!NOTE]
   >
   >**a. Independently formatted value:** `Text Value` appears in italic while the caption retains its separate formatting.
   >
   >**b. Value target:** The **[!UICONTROL Value]** indicator confirms that typography changes apply to the field value rather than the caption.
   >
   >**c. Italic:** Applies italic formatting to the field value without changing the caption.

1. Compare both areas on the canvas to check that you changed the intended target.

Double-clicking the value targets its formatting; it does not open inline caption editing. To change the field's value content, use the **[!UICONTROL Value]** property or the [configured data binding](/help/forms/interactive-communication/configure-data-binding.md).

>[!NOTE]
>
>Typography changes can affect both the caption and field value when the whole field is selected instead of a **[!UICONTROL Caption]** or **[!UICONTROL Value]** target. Check the target label before changing formatting.

## Verify saved formatting

Check the saved communication and generated preview before using the result:

1. Finish caption editing and select **[!UICONTROL Save]**.
1. Wait for the **[!UICONTROL Interactive Communication saved successfully]** notification.
1. Close and reopen the communication, then inspect the caption text and formatting.
1. Generate a **[!UICONTROL PDF Preview]** using the appropriate data option. Follow the [PDF Preview instructions](/help/forms/interactive-communication/generate-pdf-preview.md) for the available options.
1. Compare the caption and value in the PDF with the intended formatting. Check font, color, emphasis, alignment, wrapping, and whether the complete caption is visible.

## Field caption formatting FAQs

**How do I bold caption text?**

Select the words to bold before applying typography in the Adobe Experience Manager Forms Interactive Communication Editor. Double-click the caption, select the required words, and apply bold using **[!UICONTROL Typography]**. Keep the **[!UICONTROL Caption]** target active so the formatting applies to the selected caption text rather than the field value.

**Why did caption and value change?**

Whole-field selection in the Adobe Experience Manager Forms Interactive Communication Editor can apply typography changes to both the caption and field value. Double-click the intended area and confirm the **[!UICONTROL Caption]** or **[!UICONTROL Value]** target in the properties panel before applying formatting.

**How do I edit field values?**

Use the **[!UICONTROL Value]** property or [configured data binding](/help/forms/interactive-communication/configure-data-binding.md) to change field content in the Adobe Experience Manager Forms Interactive Communication Editor. Double-clicking the value area targets typography rather than opening inline text editing. Caption editing changes the field label, not the value displayed by the field.

**Can I edit locked captions?**

A content lock protects captions from editing in the Adobe Experience Manager Forms Interactive Communication Editor. The caption-formatting procedure requires a field whose caption is not protected by a content lock. Check the field's lock configuration before attempting caption edits. See [Template Lock in Interactive Communication Editor](/help/forms/interactive-communication/enable-template-lock.md) for details.

## Related tasks

Use these articles for field configuration, fonts, data binding, and preview options:

- [Text Field component](/help/forms/interactive-communication/text-field.md)
- [Add Custom Fonts to Interactive Communication Editor](/help/forms/interactive-communication/add-custom-fonts.md)
- [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [PDF Preview in Interactive Communication Editor](/help/forms/interactive-communication/generate-pdf-preview.md)

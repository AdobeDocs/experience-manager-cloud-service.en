---
title: Format Field Captions with Rich Text
description: "Learn how to edit field captions, format selected text, and style captions and values independently in the AEM Forms Interactive Communication Editor."
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
---

# Format field captions with rich text

Use rich text to emphasize all or part of a field caption in the Adobe Experience Manager (AEM) Forms Interactive Communication Editor. Edit the caption on the canvas, then use the **[!UICONTROL Typography]** controls to format it separately from the field value.

A caption is the label displayed with a field. Rich text lets you emphasize selected caption text without using the field value as the label.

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

   ![Caption target with the Typography controls and font color picker open](/help/forms/interactive-communication/assets/rich-text-caption-typography.png)

1. Click outside the caption to finish editing, and inspect the result on the canvas.

For example, select `Account Holder` in `Account Holder Name` and apply bold, leaving `Name` unchanged. Use a font size that fits the caption area, and check the layout after changing it.

For custom-font setup, see [Add Custom Fonts to Interactive Communication Editor](/help/forms/interactive-communication/add-custom-fonts.md).

## Format captions and values independently

For a field with separate caption and value areas, target the area you want to format before using **[!UICONTROL Typography]**. The steps below use a **[!UICONTROL Text Field]**.

1. Double-click the caption area. Confirm that the properties panel shows **[!UICONTROL Caption]**, then apply the caption formatting.
1. Click outside the caption to finish editing.
1. Double-click the value area. Confirm that the properties panel shows **[!UICONTROL Value]**, then use **[!UICONTROL Typography]** to style the value.

   ![Value target selected beside a separately formatted field caption](/help/forms/interactive-communication/assets/rich-text-caption-value-target.png)

1. Compare both areas on the canvas to check that you changed the intended target.

Double-clicking the value targets its formatting; it does not open inline caption editing. To change the field's value content, use the **[!UICONTROL Value]** property or the [configured data binding](/help/forms/interactive-communication/configure-data-binding.md).

>[!NOTE]
>
>Selecting the whole field without a **[!UICONTROL Caption]** or **[!UICONTROL Value]** target can apply typography changes to both areas. Check the target label before changing formatting.

## Verify saved formatting

Check the saved communication and generated preview before using the result:

1. Finish caption editing and select **[!UICONTROL Save]**.
1. Wait for the **[!UICONTROL Interactive Communication saved successfully]** notification.
1. Close and reopen the communication, then inspect the caption text and formatting.
1. Generate a **[!UICONTROL PDF Preview]** using the appropriate data option. Follow the [PDF Preview instructions](/help/forms/interactive-communication/generate-pdf-preview.md) for the available options.
1. Compare the caption and value in the PDF with the intended formatting. Check font, color, emphasis, alignment, wrapping, and whether the complete caption is visible.

## Related tasks

Use these articles for field configuration, fonts, data binding, and preview options:

- [Text Field component](/help/forms/interactive-communication/text-field.md)
- [Add Custom Fonts to Interactive Communication Editor](/help/forms/interactive-communication/add-custom-fonts.md)
- [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [PDF Preview in Interactive Communication Editor](/help/forms/interactive-communication/generate-pdf-preview.md)

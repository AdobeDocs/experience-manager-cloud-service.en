---
title: Text Box Component in Interactive Communication Editor
description: Text Box Component in Interactive Communication Editor in AEM Forms allows authors to input and display text content within a communication.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: 6bed824c-b959-4882-a5aa-dbb7fbf2f8a0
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
# Text Box Component in Interactive Communication Editor

>[!TIP]
>
>**Add and refine text boxes with Adobe CX Enterprise Coworker using plain-language prompts.** Describe the wording, placement, and formatting you need in your Interactive Communication, then refine the result through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=text-box) to get started.

## 1. Overview

The **Text Box** component in the Interactive Communication Editor of Adobe Experience Manager (AEM) Forms allows authors to input and display text content within a communication. It is one of the most fundamental and widely used components, commonly used to collect names, comments, feedback, or custom data when designing interactive communications or communication fragments.

The Text Box supports **data binding**, which lets authors combine static and dynamic content seamlessly. For example, `User's name: @name`, where `@name` is a bound data field that is populated dynamically when the document is saved as a PDF. The component also supports rich text formatting and flexible positioning for precise layout control.

![Text Box component in the Interactive Communication Editor](/help/forms/interactive-communication/assets/textbox.png)

## 2. Properties

The Text Box component provides a wide set of properties that help you configure its look, feel, and behavior.

### 2.1 Name

- **Name:** A unique identifier for the text box, such as `Text1`. The name references the component in data models, rules, and scripts, so keep it unique and avoid spaces and special characters.

### 2.2 Typography

- **Font Family:** Select a font style, such as Arial, Helvetica, or Times New Roman.
- **Font Validation:** Apply optional input constraints so that only text, numeric, or specific custom formats are accepted.
- **Text Alignment:** Align text to the left, right, center, or justified.
- **Text Styling:** Apply formatting such as bold, italic, strikethrough, and underline.
- **Lists:** Insert ordered (numbered) or unordered (bulleted) lists.

### 2.3 Position

- **Width and Height:** Set the dimensions of the text box in pixels or as a percentage relative to the container.

### 2.4 Margin

Define the spacing around the text box:

- Top
- Bottom
- Left
- Right

### 2.5 Appearance

- **Text Fill:** Customize the color and transparency of the text.
- **Fill:** Set the background color of the text box.
- **Stroke:** Add a border with the following customizable properties:
    - **Width:** The thickness of the border.
    - **Style:** Solid, dashed, or dotted.
    - **Edge:** Rounded or sharp corners.

### 2.6 Presence

- **Visible:** The default setting. The text box is displayed to the user.
- **Hidden:** The text box is included in the communication but is not shown.

## 3. Data Binding

The Text Box can mix static text with one or more dynamic values in the same block. You insert properties from a Form Data Model (FDM) into the rich-text content so that the communication populates recipient-specific data from the associated data source when it is previewed or generated.

Make sure the same form data model is specified for the Text Box content and for the Interactive Communication that includes it. When an FDM is specified, its properties appear in the left pane of the text editor.

To insert a bound property, use either method:

- **From the left pane:** Place the cursor where you want the value, select the property in the left pane, and select **Add Selected**. You can also double-click the property to insert it at the cursor position. Inserted properties are highlighted with a shaded background.
- **With the `@` symbol:** Place the cursor, type `@` followed by a search string, then select a match from the results. You can insert Form Data Model elements, Data Dictionary elements, and variables this way.

For example, type `Dear ` and then insert the `name` property to produce a personalized greeting that resolves at generation time.

For the full walkthrough, including selecting the FDM and visually mapping fields, see [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md).

## 4. Display Pattern

<!-- TODO: Confirm with SME that display patterns and XFA picture clauses apply to the rich-text Text Box component. They are commonly used with field components such as Text Field and Numeric Field. -->

You can assign a **display pattern** to a Text Box field from the **Properties** panel. Display patterns control how field values are presented to end users in the canvas preview and in the generated output. For example, you can mask a text entry as a phone number: `(555) 123-4567`.

The configured pattern is reflected immediately in the canvas preview and is preserved across save and reload cycles. For advanced use cases, you can define a custom XFA picture clause to achieve any required output format.

### Configure a display pattern

1. Select the Text Box component on the design canvas.
2. Open the **Properties** panel.
3. In the **Display Pattern** section, choose a predefined pattern or enter a custom picture clause.
4. Preview the formatted value on the canvas.

### Custom pattern example

| Pattern | Example output | Description |
|---------|----------------|-------------|
| `text{(999) 999-9999}` | (555) 123-4567 | Phone number mask |

**Picture clause symbols:**

| Symbol | Meaning |
|--------|---------|
| `9` | Matches a digit |
| `A` | Matches a letter |
| `O` | Matches an alphanumeric character |
| `X` | Matches any character |

## 5. Usage

Use the Text Box to:

- Collect customer information such as names, comments, or feedback.
- Enter alphanumeric values.
- Integrate personalized messages using bound data models.
- Embed content inside fragments for repeated use across documents.

To add a Text Box, drag it from the component library into the **Design** view or **Master** view, and then configure its behavior in the **Properties** panel.

## 6. Best Practices

- Associate each Text Box with a meaningful field label to improve accessibility.
- Use appropriate input validation to prevent data-entry errors.
- Choose a display pattern that matches how end users expect to read the value, such as a phone number, ID, or postal code.
- Validate sample data in the canvas preview before you publish.
- Use custom picture clauses only when predefined patterns do not meet your formatting needs.
- Ensure a responsive layout by setting margins and widths relative to parent containers.
- Avoid excessive font styles that can hinder readability.

By configuring the Text Box properties thoughtfully, authors can create interactive, responsive, and user-friendly communication experiences within the Interactive Communication Editor.

## See also

- [Text Field Component](/help/forms/interactive-communication/text-field.md)
- [Numeric Field Component](/help/forms/interactive-communication/numeric-field.md)
- [Date Field Component](/help/forms/interactive-communication/date-field.md)
- [Date/Time Field Component](/help/forms/interactive-communication/date-time-field.md)
- [Unbound Variable Component](/help/forms/interactive-communication/unbound-variable.md)
- [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [Use the Rule Editor in Interactive Communication Editor](/help/forms/interactive-communication/use-the-rule-editor.md)

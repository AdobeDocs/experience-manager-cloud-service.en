---
title: Text Field component in Interactive Communication Editor
description: Text Field component in Interactive Communication Editor  in AEM Forms to enables authors to display information such as names, addresses, comments, or numeric IDs.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: 6bb41cf2-8a9d-499c-979b-b0ee7d092e11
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
# Text Field component in Interactive Communication Editor 

>[!TIP]
>
>**Add and update text fields with Adobe CX Enterprise Coworker using plain-language prompts.** Describe the labels, values, formatting, or bindings you need in your Interactive Communication, then refine the result through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=text-field) to get started.


## 1. Introduction 

The Text Field component in the Interactive Communication (IC) editor enables authors to display information such as names, addresses, comments, or numeric IDs. The value shown in the text field is either predefined (static) or filled dynamically using data binding. It supports single-line entries, validation rules, and flexible formatting, making it one of the most widely used and versatile elements in personalized communications. 

![Find IC Doc](/help/forms/interactive-communication/assets/textfield.png)

## 2. Properties 

2.1 Basic Field 

- **Name:** Define a unique identifier for the field, used in data models, rules, and scripts. 

- **Caption:** Display the onscreen label shown to users (e.g., "First Name"). 

- **Value:** Display text such as names, addresses, remarks, or other details. The value is either static or derived from data binding. 

- **Reserve:** Set the alignment of the value, left, right, top, or bottom or specify a custom position using units like millimeters (e.g., 20 mm). 

- **Appearance:** Set the appearance of the value box as None, Solid Box, or Underline based on the desired visual layout. 

>[!NOTE]
>
> The text field supports text wrapping. When the entered text exceeds the available width, it automatically wraps to the next line, ensuring that all content remains visible without requiring horizontal scrolling.

2.2 Typography 

Controls the visual style of the typed characters: 

- **Font Validation:** Apply optional constraints to validate the format of the displayed value, such as allowing only alphabets, numbers, or specific custom patterns. 

- **Font Size:** Adjust the size of the text within the field using point values like 10 pt, 12 pt, 20 pt, etc., to ensure readability and alignment with design standards. 

2.3 Position 

Defines the field's placement within the layout: 

- **X / Y coordinates** 

- **Width and Height** (mm, px, or %) 

2.4 Margin 

Specifies spacing around the field container: 

- Top (Up) 

- Bottom (Down) 

- Left 

- Right 

2.5 Appearance 

Styles the field container itself: 

- **Fill:** Set the background color of the text box. This helps distinguish input areas or align them with brand colors. 

- **Stroke:** Add borders around the text box with the following customizable properties: 

- **Width:** Define the thickness of the border. 

- **Style:** Choose from solid, dashed, or dotted border styles. 

- **Edge:** Select the shape of the corners—either rounded or sharp. 

- **Radius:** Adjust the corner curvature using radius values (e.g., 4 px, 10 px) for a softer or more angular look. 

2.6 Presence 

Determines visibility at runtime: 

- **Visible:** Shown and occupies space 

- **Hidden (keeps space):** Invisible but layout space is reserved  

2.7 Data Binding 

Links the text field to a data source to display values dynamically or statically within the communication. 

- **Data Binding Type:** Specifies how the field connects to a data source or schema. 

- **Use Name:** Binds the text field using the field name defined in the data model or schema, allowing dynamic text display based on external data. 

- **Use Global Data:** Connects the field to global data that is shared across the entire communication for consistent information display. 

- **No Data Binding:** Keeps the field unlinked from any backend source. It is used to display static values or text meant for visual context only. 

## 3. Usage 

Common scenarios include: 

- Capturing personal details (names, addresses, phone numbers) 

- Accepting comments or feedback (multiline) 

- Entering policy numbers or account IDs 

- Collecting short numeric values such as PIN codes or OTPs 

Authors can place the field in subforms or layout grids for alignment and attach validation rules (length limits, regex patterns) to ensure clean input. 

## 4. Best Practices 

- Apply validation (mandatory flags, pattern checks) for immediate feedback. 

- Provide meaningful Reserve text for printed or read-only views. 

- Keep typography consistent with brand guidelines. 

- Reduce field width on mobile layouts to fit smaller screens. 

- Bind directly to the data model whenever possible for simpler maintenance. 

The Text Field component in the IC editor is a versatile building block that streamlines data capture. When configured thoughtfully, with well-chosen typography, clear labels, proper validation, and solid data binding, it delivers a seamless, user-friendly experience and reliable data for downstream processing.

## See also

- [Text Box Component](/help/forms/interactive-communication/text-box.md)
- [Numeric Field Component](/help/forms/interactive-communication/numeric-field.md)
- [Unbound Variable Component](/help/forms/interactive-communication/unbound-variable.md)
- [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [Use the Rule Editor in Interactive Communication Editor](/help/forms/interactive-communication/use-the-rule-editor.md)


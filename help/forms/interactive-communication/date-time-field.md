---
title: Date/Time Field  in Interactive Communication Editor
description: Date/Time Field Component in Interactive Communication Editor  in AEM Forms to enables authors to insert fields where users can select or enter date and/or time values.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms)."
exl-id: 7ac93d8c-5454-4789-a7cd-438571a9ff28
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
# Date/Time Field Component in Interactive Communication Editor 

>[!TIP]
>
>**Add and configure date/time fields with Adobe CX Enterprise Coworker using plain-language prompts.** Describe the labels, date and time formats, and placement you need in your Interactive Communication, then refine the result through conversation. [Explore the capabilities and try example prompts](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=date-time-field) to get started.


## 1. Introduction 

The **Date/Time Field** component in the Interactive Communication (IC) editor enables authors to insert fields where users can select or enter date and/or time values. This component is commonly used for capturing information like date of birth, appointment schedules, booking slots, or document issue/expiry dates. 

The field supports various formatting options (e.g., DD/MM/YYYY, 24-hour or 12-hour formats), validation constraints, and customization of appearance to match the communication design. It enhances user experience by reducing manual input errors and promoting consistency in data collection. 

![Find IC Docu](/help/forms/interactive-communication/assets/datetime.png)

## 2. Display Pattern

You can assign a **display pattern** to a Date/Time field from the **Properties** panel — for example: **04/01/2007 2:30 PM**.

The configured pattern is immediately reflected in the canvas preview and is preserved across save and reload cycles. For advanced use cases, you can define a **custom XFA picture clause** to achieve any desired output format.

### Configure a display pattern

1. Select the Date/Time Field component on the design canvas.
2. Open the **Properties** panel.
3. In the **Display Pattern** section, choose a predefined pattern or enter a custom picture clause.
4. Preview the formatted value on the canvas.

### Custom pattern example (Date/Time)

| Pattern | Example output | Description |
|---------|----------------|-------------|
| `date{MM/DD/YYYY} time{HH:MM}` | 04/01/2007 14:30 | Combined date and time |

**Common time tokens:**

| Token | Meaning |
|-------|---------|
| HH | 24-hour hour |
| h | 12-hour hour |
| MM | Minutes |
| A | AM / PM |

>[!NOTE]
>
> Underlying Date/Time values must conform to **ISO 8601** in **YYYY-MM-DDTHH:MM** format (for example, `2007-04-01T14:30`). Values that do not follow this format are displayed as-is, without pattern formatting applied.

## 3. Properties 

The Date/Time Field component includes several configurable properties: 

2.1. Basic Field 

- **Name:** A unique identifier for the field. Used for referencing in rules, expressions, and data bindings. 

- **Caption:** The label displayed alongside the field to indicate its purpose (e.g., "Date of Birth"). 

- **Date:** Allows users to pick or input a calendar date. 

- **Time:** Enables entry or selection of specific time values if configured. 

- **Reserve:** A fallback value displayed when no input is provided, useful for read-only or print scenarios. 

- **Appearance:** Select a visual style such as underlined, bordered, or flat for consistent UI rendering. 

2.2. Typography 

Controls the style of the text inside the date/time field: 

- **Font variation:** Options include Regular, Bold, Italic depending on theme requirements. 

- **Font size:** Default set to 10 pt to maintain consistency with form layout. 

2.3. Position 

- **Description:** Defines the placement of the date/time field on the form layout. 

- **Settings:** 

    - **X and Y coordinates** 

    - **Height and width** (measured in mm or pixels) for sizing the field precisely. 

2.4. Margin 

Defines spacing around the field for clean alignment and layout flexibility: 

- Top (Up) 

- Bottom (Down) 

- Left 

- Right 

2.5. Appearance 

Defines the container's styling to maintain visual consistency and clarity: 

- **Fill:** Background color of the field. 

- **Stroke:** Border color around the field. 

- **Width:** Thickness of the border. 

- **Style:** Border types such as solid, dashed, or none. 

- **Edges:** Choose from sharp or rounded corners depending on form theme. 

2.6. Presence 

Determines how the field behaves at runtime: 

- **Visible:** The field is shown to users and occupies layout space. 

- **Hidden (keeps space):** The field is not visible but space is still reserved for it in the layout. 

2.7. Data Binding 

Links the field to a data source to store or retrieve values. 

- **Data Binding Type:** Specifies how the field connects to data. 

- **Use Name:** Binds the field using the field name defined in the schema. 

- **Use Global Data:** Connects the field to global-level data shared across the communication. 

- **No Data Binding:** Field is not connected to any backend data (used for visual only or calculated values). 

## 4. Usage

The Date/Time Field is ideal in scenarios where consistent temporal data is required. Common use cases include: 

- Capturing Date of Birth, Appointment Date, or Event Time 

- Logging Document Issue/Expiry Dates 

- Selecting Delivery or Pickup Slots 

- Recording Transaction Timestamps 

Authors can combine the field with layout containers, validations, or conditional rules to control format, required fields, and context-sensitive visibility. 

## 5. Best Practices

- Use clear captions such as "Select a date" or "Appointment Time" to guide users. 

- Enable date/time picker for better UX and fewer input errors. 

- Apply format restrictions (e.g., future dates only) when needed. 

- Provide a reserve value for accessibility or print fallback. 

- Keep typography and appearance consistent with the overall form design. 

- Bind the field to a valid schema path to ensure proper data capture and processing. 

The Date/Time Field component in the Interactive Communication editor is a powerful and user-friendly component that streamlines time-based input. With the right configuration of styling, data handling, and layout controls, it enables clean, reliable, and intuitive form experiences for both users and backend systems.

## See also

- [Text Box Component](/help/forms/interactive-communication/text-box.md)
- [Numeric Field Component](/help/forms/interactive-communication/numeric-field.md)
- [Date Field Component](/help/forms/interactive-communication/date-field.md)
- [Unbound Variable Component](/help/forms/interactive-communication/unbound-variable.md)
- [Configure Data Binding in Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [Use the Rule Editor in Interactive Communication Editor](/help/forms/interactive-communication/use-the-rule-editor.md)


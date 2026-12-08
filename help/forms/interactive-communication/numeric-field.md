---
title: Numeric Field in AEM Forms Interactive Communication
description: Learn how to add a Numeric Field in the AEM Forms Interactive Communication Editor. Configure values, captions, typography, layout, appearance, and binding.
products: SG_EXPERIENCEMANAGER/Cloud Service/FORMS
feature: Interactive Communication
role: User, Developer, Admin
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
exl-id: 1f6bda20-7bce-4cfd-9985-f8b49d6e50e0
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

# Numeric Field component in AEM Forms Interactive Communication {#numeric-field-component-in-interactive-communication-editor}

<a id="introduction"></a>

The **Numeric Field** component in the Interactive Communication Editor of Adobe Experience Manager (AEM) Forms displays a numeric value with a caption. Use it for amounts, balances, quantities, and other numbers in customer communications. A caption identifies what a number represents, while consistent typography and spacing make related figures easier to read.

Configure the field's properties independently, or connect it to data through its binding settings. The examples below show how to configure and save a field in a separate SecurBank demonstration communication with the caption `Balance (USD)` and synthetic value `1234.21`. These are author-entered examples, not component defaults.

You can make changes to a Numeric Field in two ways:

- [Use plain-text prompts in Adobe CX Enterprise Coworker](#use-coworker) to describe the changes you want.
- [Use the IC Editor UI manually](#usage) to configure the field through its Properties panel.

## Properties panel {#properties-panel}

Select a Numeric Field on the canvas, or select its name in **Component Hierarchy**, to view its settings in the right-hand **Properties** panel. The panel heading is **Number Field**. If the panel is hidden, select **Show properties panel** in the top toolbar, just before **PDF Preview**.

![Show properties panel icon and tooltip immediately before PDF Preview in the editor toolbar.](/help/forms/interactive-communication/assets/text-box-properties-panel-icon.png){width="225"}

The first controls configure the field's name, caption, value, caption space, and value-box appearance. Expand the property groups below them for additional settings.

## Numeric Field properties {#properties}

Use the links below to go directly to a property group.

| Property group | What you configure |
| --- | --- |
| [Field properties](#field-properties) | Name, caption, numeric value, caption space, and value-box appearance. |
| [Typography](#typography) | Font family, variation, size, and vertical alignment. |
| [Position](#position) | Dimensions, coordinates, and expansion settings. |
| [Margin](#margin) | Spacing at the top, bottom, left, and right. |
| [Appearance](#appearance) | Background fill, border color, thickness, style, and corners. |
| [Presence](#presence) | Whether the field is visible or hidden. |
| [Data binding](#data-binding) | Binding type and the field's binding reference. |

### Field properties {#field-properties}

Configure the numeric value and the caption that explains it.

| Property | What it controls |
| --- | --- |
| **Name** | The component identifier shown in **Component Hierarchy**. Use a descriptive name, such as `securbankBalance`. |
| **Caption** | The label displayed with the value, such as `Balance (USD)`. |
| **Value** | The numeric value entered by the author, such as `1234.21`. |
| **Reserve** | The space allocated to the caption. The example uses `25 mm`; this is not a fallback value for missing data. |
| **Placement** | The caption's placement relative to the value: **Left**, **Right**, **Top**, **Bottom**, or **None**. The example uses **Left**. |
| **Appearance** | The value-box treatment: **None**, **Solid Box**, or **Underline**. This control is separate from the expandable **Appearance** group. |

### Typography {#typography}

Set the typeface and vertical alignment for the field.

![SecurBank Numeric Field with Balance (USD) and 1234.21 on the canvas, Component Hierarchy on the left, and Typography expanded on the right. Lettered callouts identify the controls described below.](assets/numeric-field-securbank-typography-annotated-bordered.png)

| Screenshot key |
| --- |
| **a.** Font Family<br>**b.** Font Variation<br>**c.** Font size<br>**d.** Top, Middle, and Bottom alignment |

| Property | What it controls |
| --- | --- |
| **Font Family** | The typeface. The example uses Myriad Pro. |
| **Font Variation** | A variation available for the selected font. The example uses Regular. |
| **Font size** | The text size in points (`pt`). The example uses `10 pt`. |
| **Top**, **Middle**, **Bottom** | Vertical alignment within the field. The example uses **Middle**. |

Typography controls the presentation of the number. It does not configure numeric range or length validation.

### Position {#position}

Set the field's size and location. The illustrated dimensions and coordinates are in millimeters (`mm`).

![Full SecurBank editor showing the Numeric Field and its Position and Margin controls in the right-hand Properties panel. Lettered callouts identify the controls described below.](assets/numeric-field-securbank-position-annotated-short-bordered.png)

| Screenshot key |
| --- |
| **a.** W: field width<br>**b.** H: field height<br>**c.** X: horizontal position<br>**d.** Y: vertical position<br>**e.** Expand to Fit: Horizontal<br>**f.** Expand to Fit: Vertical |

| Property | What it controls |
| --- | --- |
| **W** | The field width. The example uses `100 mm`. |
| **H** | The field height. The example uses `12 mm`. |
| **X** | The horizontal position within the containing layout. The example uses `25 mm`. |
| **Y** | The vertical position within the containing layout. The example uses `40 mm`. |
| **Expand to Fit: Horizontal** | Allows the field to grow in width to accommodate its content. |
| **Expand to Fit: Vertical** | Allows the field to grow in height to accommodate its content. |

Both expansion options are cleared in the example. Keep the corresponding option cleared when a dimension must remain fixed, and check that the caption and longest expected value fit.

### Margin {#margin}

Adjust the spacing around the field using the four directional controls.

![Full SecurBank editor showing Component Hierarchy on the left, the Numeric Field on the canvas, and Margin expanded with all four controls set to 1 mm in the Properties panel. Lettered callouts identify the controls described below.](assets/numeric-field-securbank-margin-annotated-short-bordered.png)

| Screenshot key |
| --- |
| **a.** Left margin<br>**b.** Right margin<br>**c.** Top margin<br>**d.** Bottom margin |

| Property | What it controls |
| --- | --- |
| **Top** (up arrow) | Spacing at the top. |
| **Bottom** (down arrow) | Spacing at the bottom. |
| **Left** (left arrow) | Spacing on the left. |
| **Right** (right arrow) | Spacing on the right. |

In the screenshot, each margin control is set to `1 mm`. These values illustrate the demo's spacing; they are not prescribed settings. **Margin** controls spacing around the field, whereas **Reserve** allocates space to its caption.

### Appearance {#appearance}

Configure the field's background and outer border. Use the separate **Appearance** control under [Field properties](#field-properties) for the value-box treatment.

![Full SecurBank editor with Numeric Field Appearance and Presence groups expanded in the Properties panel. Lettered callouts identify the controls described below.](assets/numeric-field-securbank-appearance-annotated-short-bordered.png)

| Screenshot key |
| --- |
| **a.** Fill<br>**b.** Stroke color<br>**c.** Edit Together<br>**d.** Border thickness<br>**e.** Style<br>**f.** Edges<br>**g.** Presence: Visible |

| Property | What it controls |
| --- | --- |
| **Fill** | The background fill type, including **None**, **Solid**, gradient, and pattern options. |
| **Stroke** | The border color. |
| **Stroke** side control | Whether border sides are configured together or separately. |
| **Border** | The border thickness, shown in `mm` in this example. |
| **Style** | No border, solid, dashed, or dotted border styles. |
| **Edges** | Corner settings, including the radius when rounded corners are enabled. |

The example has **Fill** set to **None** and the no-border style selected. The displayed `0.19 mm` border thickness does not by itself enable a visible border.

### Presence {#presence}

Choose whether the Numeric Field is displayed. The [Appearance screenshot](#appearance) also shows this control.

| Property | What it controls |
| --- | --- |
| **Visible** | Displays the field. |
| **Hidden** | Hides the field. Select its name in **Component Hierarchy** to access its properties again. |

### Data binding {#data-binding}

Choose how the Numeric Field is associated with data.

![Full SecurBank editor showing Numeric Field Presence and Data Binding controls, with Use name selected for securbankBalance. Lettered callouts identify the controls described below.](assets/numeric-field-securbank-binding-annotated-short-bordered.png)

| Screenshot key |
| --- |
| **a.** Presence: Visible<br>**b.** Use name<br>**c.** Use global data<br>**d.** No data binding<br>**e.** Data Binding reference |

| Property | What it controls |
| --- | --- |
| **Data Binding Type: Use name** | Uses the field's name as its binding reference. |
| **Data Binding Type: Use global data** | Selects global data binding for the field. |
| **Data Binding Type: No data binding** | Disables data binding for the field. |
| **Data Binding** | Shows the binding reference for the selected type. With **Use name** selected, the example shows `Use name (securbankBalance)`. |

The demo has no connected form data model. It illustrates the available binding controls, not a verified data-prefill result. For form data model setup and field mapping, see [Configure data binding in the Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md).

## Configure a Numeric Field {#usage}

Add a field to a communication or reusable fragment, then configure its caption and numeric value.

1. In **[!UICONTROL Design]** or **[!UICONTROL Master]** view, drag **[!UICONTROL Numeric Field]** from the **[!UICONTROL Object Library]** onto the canvas.
1. Select the field and open the [Properties panel](#properties-panel).
1. Enter a descriptive **[!UICONTROL Name]**, such as `securbankBalance`.
1. Enter a **[!UICONTROL Caption]**, such as `Balance (USD)`, and a numeric **[!UICONTROL Value]**, such as `1234.21`.
1. Set **[!UICONTROL Reserve]** and caption placement, then configure the [property groups](#properties) for your layout.
1. If the field needs a data source, follow the shared [data-binding procedure](/help/forms/interactive-communication/configure-data-binding.md).
1. Check the caption, value, and spacing on the canvas. Open **[!UICONTROL PDF Preview]**, then select **[!UICONTROL No Data]** or **[!UICONTROL Using Local Data]**, as appropriate, to inspect the generated output for your communication.
1. Select **[!UICONTROL Save]** to save the communication.

### Display patterns {#display-pattern}

A numeric display pattern controls how a value is presented, for example as currency or a partially masked identifier. It is not a numeric validation rule.

Watch how to mask numeric identifiers using predefined and custom display patterns.

>[!VIDEO](assets/aem-forms-mask-numeric-overview.mp4)

#### Configure a display pattern {#configure-a-display-pattern}

Where **Display type** and **Pattern** are available, select a predefined display type or choose **Custom** and enter a numeric picture clause. Check the formatted value on the canvas. For the complete procedure and partial- and full-masking examples, see [Mask numeric values](/help/forms/interactive-communication/howto/mask-numeric-identifier.md).

#### Custom numeric pattern example {#custom-pattern-example-numeric}

The existing currency example uses the numeric value `1234.21`:

| Pattern | Example output | Description |
| --- | --- | --- |
| `num{$z,zzz,zz9.99}` | `$1,234.21` | Currency with a thousands separator and two decimal places. |

| Symbol | Meaning |
| --- | --- |
| `9` | A required digit position. |
| `z` | An optional digit position that suppresses leading zeros. |
| `m` | Masks significant integer digits with `*` and suppresses leading zeros. |

See the masking guide's [symbols and limits](/help/forms/interactive-communication/howto/mask-numeric-identifier.md#pattern-considerations) before choosing a pattern for identifiers of different lengths.

## Use Adobe CX Enterprise Coworker {#use-coworker}

Use Adobe CX Enterprise Coworker to request supported changes to a Numeric Field in plain language. You need Coworker access with Interactive Communication capabilities enabled for your environment and permission to edit the communication.

1. Open the intended communication in the IC Editor.
1. Select **[!UICONTROL CoWorker Chat]** ![Coworker Chat icon](/help/ai-in-aem/agentic-capabilities/brand-experience/experience-production/forms/assets/spectrum-ai-mark.svg){width="20"} in the application header.
1. Identify the field by name and describe the change. State which properties and surrounding content must remain unchanged.

For example, use this prompt for the balance field in a SecurBank credit-card statement:

> Make securbankBalance 110 mm wide. Keep its caption, value, binding, and all other content unchanged.

![SecurBank credit-card statement in the IC Editor with the Numeric Field width set to 110 mm and the Coworker prompt and response visible](assets/numeric-field-securbank-coworker-credit-card-light.png)

In this example, Coworker changes the width of `securbankBalance` from 100 mm to 110 mm. Its **Balance (USD)** caption, value of `1234.21`, and data binding remain unchanged.

Review any proposed scope before approving changes. Component locks and permissions still apply.

After the edit, check the field's width, caption, value, and surrounding layout on the canvas. Review the PDF output as appropriate, then select **[!UICONTROL Save]** to keep accepted changes. Coworker edits are not saved or published automatically.

For access requirements, supported requests, and limitations, see [Interactive Communications agentic capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/brand-experience/experience-production/interactive-communication-use-cases?utm_source=experienceleague&utm_medium=referral&utm_campaign=ic-coworker&utm_content=numeric-field).

## Best practices {#best-practices}

<a id="best-practices-1"></a>

Use these practices to keep numeric values readable and maintainable:

- Use captions that identify the number and its units, such as a currency code or quantity unit.
- Leave enough caption reserve for longer labels, and enough field width for the longest expected value.
- Use a [Text Field](/help/forms/interactive-communication/text-field.md) when a value must be treated as text, such as an identifier containing letters.
- Check zero, negative, decimal, and long numeric values that occur in your data. Do not infer input validation from a display pattern.
- Allow space for any selected expansion option so the field does not overlap adjacent content.
- Check data-bound values with representative data before publishing. The static example does not validate your data connection.
- Keep typography, margins, and number formatting consistent across related fields.

## See also {#see-also}

Use these articles for related components and shared authoring procedures:

- [Mask numeric values](/help/forms/interactive-communication/howto/mask-numeric-identifier.md)
- [Text Box component](/help/forms/interactive-communication/text-box.md)
- [Text Field component](/help/forms/interactive-communication/text-field.md)
- [Date Field component](/help/forms/interactive-communication/date-field.md)
- [Date/Time Field component](/help/forms/interactive-communication/date-time-field.md)
- [Unbound Variable component](/help/forms/interactive-communication/unbound-variable.md)
- [Configure data binding in the Interactive Communication Editor](/help/forms/interactive-communication/configure-data-binding.md)
- [Use the Rule Editor in the Interactive Communication Editor](/help/forms/interactive-communication/use-the-rule-editor.md)

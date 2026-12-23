---
title: Troubleshoot nested rules and custom functions
description: Learn how to troubleshoot inconsistent nested rules and missing or failing custom functions in AEM Forms as a Cloud Service with Adaptive Forms Core Components.
feature: Adaptive Forms, Core Components
role: Developer
level: Intermediate
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
hide: true
---

# Troubleshoot nested rules and custom functions

Use this article when nested conditions produce inconsistent outcomes across fields, or a reusable custom function is unavailable or fails when a rule runs. The article applies to Adaptive Forms based on Core Components in Adobe Experience Manager Forms as a Cloud Service.

## Issue

Fields that should follow the same business rule behave differently after copies of the condition are edited separately. When you move the shared logic into a custom function, the function might not appear in the rule editor or might fail when invoked.

## Cause

Separately maintained copies of a condition can diverge when their logic is edited independently. If a custom function is unavailable, check that the form loads its client library and that the JavaScript follows the documented function formats. The function's parameters must match the rule's inputs.

The [custom-function documentation](/help/forms/create-and-use-custom-functions.md) requires a JavaScript annotation comment, at least `/** */`, before an arrow function or function expression. Without it, the function doesn't appear in the rule editor. A final `scope` parameter is intentionally omitted from the exposed arguments.

Custom functions don't support regular expression literals such as `/^abc$/`; they cause errors at runtime. Use the `RegExp` constructor instead, for example `new RegExp("^abc$")`.

## Resolution

Use the following checks to align the rules and their inputs.

1. Check the intended AND/OR grouping against [nested expressions](/help/forms/rule-editor-core-components-usecases.md#nestedexpressions). For the shipping example: `allowed country AND (total >= 100 OR nonempty promo) AND NOT restricted`. Grouping clarifies one condition; it does not synchronize independently copied rules.
1. Move shared logic into one reusable function returning a boolean. Follow [Create a custom function](/help/forms/custom-function-core-component-create-function.md#create-client-library) and [Add the client library](/help/forms/custom-function-core-component-create-function.md#use-custom-function). Use [documented annotations](/help/forms/create-and-use-custom-functions.md) for parameter types, the optional promo parameter, and return type. Keep any `scope` parameter last.
1. Configure the restricted-item Check Box to pass booleans: set **[!UICONTROL Data type of submitted value]** to **[!UICONTROL Boolean]**, **[!UICONTROL When Checked, return value]** to `true`, turn on **[!UICONTROL Preserve Uncheck state value]**, and set **[!UICONTROL When Unchecked, return value]** to `false`.

   With **[!UICONTROL String]** as the data type and **[!UICONTROL Preserve Uncheck state value]** enabled, an unchecked box can pass the string `"false"`. This string is truthy and prevents the example from applying free shipping.

   Map country, numeric total, promo, and restricted values to the corresponding function parameters. If you omit the optional promo input, keep the restricted-item value mapped to the fourth parameter.
1. Compare the same function output with boolean `true` in each affected rule. Show the eligibility message in **[!UICONTROL Then]** and hide it in **[!UICONTROL Else]**. Follow [Write rules](/help/forms/rule-editor-core-components-user-interface.md#write-rules) for **[!UICONTROL Add Else Section]**. Remove or update older rules that apply conflicting actions to the same field.
1. Check function results and rendered outcomes separately. Test totals below, at, and above `100`; a nonempty promo below the threshold; a disallowed country; and a restricted item. Confirm all affected fields change consistently.

## Code samples

The following three files define a client library for the shipping example. Replace `myproject` with your application's name and integrate the files using the linked client library setup. Add `myproject.forms.shipping` to the form container's **[!UICONTROL Client library category]**.

Pass a country code, numeric total, optional promo string, and boolean restricted-item value. Any nonempty promo text satisfies the promo part of the condition. `isValidPromoCodeFormat` checks only the format; it doesn't confirm that a promotion exists or can be redeemed. Neither function needs a `scope` parameter.

>[!BEGINTABS]

>[!TAB .content.xml]

Path: `ui.apps/src/main/content/jcr_root/apps/myproject/clientlibs/clientlib-shipping/.content.xml`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:jcr="http://www.jcp.org/jcr/1.0"
    jcr:primaryType="cq:ClientLibraryFolder"
    allowProxy="{Boolean}true"
    categories="[myproject.forms.shipping]"/>
```

>[!TAB js.txt]

Place this file in the same client library folder.

```text
#base=js
shipping.js
```

>[!TAB shipping.js]

Place this file in the client library's `js` folder.

```javascript
const ALLOWED_SHIPPING_COUNTRIES = ["US", "CA", "GB", "DE", "FR"];
const FREE_SHIPPING_THRESHOLD = 100;

/**
 * Checks the shared free-shipping condition.
 * @name isEligibleForFreeShipping
 * @param {string} country Country code.
 * @param {number} total Order total.
 * @param {string=} promo Optional promo text.
 * @param {boolean} restricted Whether the item is restricted.
 * @return {boolean}
 */
var isEligibleForFreeShipping = (country, total, promo, restricted) => {
    const allowed = ALLOWED_SHIPPING_COUNTRIES.indexOf(country) !== -1;
    const nonemptyPromo = (promo || "").trim().length > 0;
    return allowed && (total >= FREE_SHIPPING_THRESHOLD || nonemptyPromo) && !restricted;
};

/**
 * Checks promo text format only, not validity or redemption.
 * @name isValidPromoCodeFormat
 * @param {string} promo Promo text.
 * @return {boolean}
 */
var isValidPromoCodeFormat = function (promo) {
    const pattern = new RegExp("^[A-Z0-9]{6,12}$");
    return pattern.test(promo || "");
};
```

>[!ENDTABS]

The eligibility function treats missing, empty, or whitespace-only promo text as no promo. The format function accepts only 6 to 12 uppercase letters or digits; it does not trim or change case. Both functions return booleans and leave form actions to the rules that use their output.

## Downloads

[Download the nested-rule shipping project-source ZIP](../assets/rule-editor-nested-conditions-custom-functions-source.zip).

The archive contains the three client library files shown above, a README with integration instructions, and LICENSE and NOTICE files. It is source integration material, not a ready-to-install content package or a complete form. Follow the README to merge it into your project and configure the form's rules.

## See also

For related setup and rule-authoring guidance, see:

- [Custom-function annotations and supported formats](/help/forms/create-and-use-custom-functions.md)
- [Create and add custom functions](/help/forms/custom-function-core-component-create-function.md)
- [Nested expressions](/help/forms/rule-editor-core-components-usecases.md#nestedexpressions)
- [Write rules and add Else outcomes](/help/forms/rule-editor-core-components-user-interface.md#write-rules)

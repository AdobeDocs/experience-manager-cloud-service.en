---
title: Troubleshoot choice-field rules in AEM Forms
description: Learn how to troubleshoot choice-field rules in AEM Forms Core Components, using data values instead of display text when configuring conditional logic.
feature: Adaptive Forms, Core Components
role: Developer
level: Intermediate
hide: true
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
---

# Troubleshoot choice-field rules in AEM Forms {#troubleshoot-choice-field-rules}

Use this article to troubleshoot choice-field conditions in Adaptive Forms based on Core Components in Adobe Experience Manager Forms (AEM Forms) as a Cloud Service.

## Issue

In an Adaptive Form based on Core Components, a condition for a Drop-down List, Radio Button, Check Box Group, or Switch does not match the selected option. For example, a condition compares `United States`, but the Drop-down List's configured **[!UICONTROL Data value]** is `US`.

## Cause

Choice-field conditions evaluate the selected **[!UICONTROL Data value]**, not its **[!UICONTROL Display text]**. A comparison fails when it uses a label that differs from the configured value.

For this example, the Drop-down List uses the string `US`, the Check Box Group uses an array such as `["express"]`, and the Switch uses the configured strings `on` and `off`. Changing only the display labels leaves these values unchanged.

## Resolution {#resolution}

1. Check each option's **[!UICONTROL Data value]** and submitted type. For this example, use a single-select String Drop-down List with `US`, a String Check Box Group option with `express`, and a String Switch with `on` and `off`. Enable **[!UICONTROL Preserve Uncheck state value]** if you need the Switch to return `off` when unchecked.
1. In custom functions that accept a field object, read `field.$value`. Compare scalar values directly, check array membership for the Check Box Group, and compare the Switch against its configured on-value rather than assuming it always returns a Boolean.
1. Follow the existing [guide to creating and using custom functions](../custom-function-core-component-create-function.md) to register the functions and use them in Rule Editor conditions, passing the corresponding field object.
1. Check matching, nonmatching, empty, multiple-selection, and checked/unchecked cases. Change only the display labels and confirm that conditions using the same data values still work.

## Code samples

These examples assume the String-valued configuration above.

>[!BEGINTABS]

>[!TAB .content.xml]

Path: `ui.apps/src/main/content/jcr_root/apps/myproject/clientlibs/clientlib-choice-field-rules/.content.xml`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:jcr="http://www.jcp.org/jcr/1.0" xmlns:cq="http://www.day.com/jcr/cq/1.0"
    jcr:primaryType="cq:ClientLibraryFolder"
    allowProxy="{Boolean}true"
    categories="[myproject.choice-field-rules]"/>
```

>[!TAB js.txt]

In the same folder, `js.txt` includes the custom functions:

```text
#base=js
choice-field-rules.js
```

>[!TAB choice-field-rules.js]

Place this code in the client library's `js/choice-field-rules.js`:

```javascript
/**
 * @name isDomesticDestination
 * @param {object} destinationCountry
 * @param {scope} globals
 * @returns {boolean}
 */
function isDomesticDestination(destinationCountry, globals) {
    return !!destinationCountry && destinationCountry.$value === 'US';
}

/**
 * @name hasExpressHandlingSelected
 * @param {object} handlingOptions
 * @param {scope} globals
 * @returns {boolean}
 */
function hasExpressHandlingSelected(handlingOptions, globals) {
    var selectedValues = (handlingOptions && handlingOptions.$value) || [];
    return selectedValues.indexOf('express') !== -1;
}

/**
 * @name isAutoRenewEnabled
 * @param {object} autoRenew
 * @param {scope} globals
 * @returns {boolean}
 */
function isAutoRenewEnabled(autoRenew, globals) {
    return !!autoRenew && autoRenew.$value === 'on';
}
```

>[!ENDTABS]

## Get this example

Download the [choice-field rules project source](../assets/choice-field-rules-source.zip).

The archive contains the client library files shown above and an integration README. Copy the client library into your project's `ui.apps` module, replace `myproject` with your project namespace, and deploy through your normal pipeline. Then attach `myproject.choice-field-rules` to the form and configure the fields and rules as described in [Resolution](#resolution).

This ZIP is project source, not an installable AEM content package, a complete AEM project, or a ready-made form. It does not include a JSON Schema or Form Data Model import.

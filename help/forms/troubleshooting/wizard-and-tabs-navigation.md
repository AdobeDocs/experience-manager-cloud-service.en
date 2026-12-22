---
title: Troubleshoot Wizard and Tabs navigation
description: Learn how to troubleshoot Wizard step validation and custom Tabs navigation in Adaptive Forms based on Core Components, including production JavaScript failures.
feature: Adaptive Forms, Core Components
role: Developer
level: Intermediate
hide: true
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
---

# Troubleshoot Wizard and Tabs navigation {#troubleshoot-wizard-and-tabs-navigation}

Use these checks when a Wizard advances past incomplete fields or custom Wizard and Tabs navigation stops working after a production build. This article applies to Adaptive Forms based on Core Components, not Foundation Components.

## Issue

You encounter either of these behaviors:

- Selecting **[!UICONTROL Next]** advances the Wizard even though fields in the current step are incomplete.
- Custom step-change or tab-change logic works in development but stops running after the project's JavaScript is bundled and minified.

A missing Foundation Components **Step Completion Expression** setting is not itself a Core Components defect. Wizard steps use their fields' validation constraints; horizontal and vertical tabs allow users to switch sections.

## Cause

**Wizard validation:** The Wizard validates the current step's fields before advancing. An empty optional field without another validation constraint is not invalid. Validation is bypassed in the authoring editor, so test the rendered form outside edit mode. Foundation Components settings and GuideBridge calls are not interchangeable with Core Components APIs.

**Production JavaScript:** Bundling can keep a function inside a module instead of exposing it to other scripts. Depending on the build configuration, optimization can also rename identifiers or remove unused code. Property-name mangling is a separate option. Diagnose the deployed JavaScript and browser errors before attributing a navigation failure to minification.

Terser's `mangle.reserved` protects identifiers from renaming, not unused-code removal or property-name mangling. A helper exposed explicitly through a stable `window` namespace does not need its internal function names preserved under ordinary identifier mangling.

## Resolution

### Wizard advances past incomplete fields

1. Open the rendered form outside edit mode. Confirm that the layout is a Wizard rather than horizontal or vertical tabs.
1. For each field that must be completed, enable **[!UICONTROL Required]** or configure the appropriate validation rule. Do not look for a Foundation Components Step Completion Expression. See the [Wizard component documentation](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/wizard) for normal configuration.
1. Leave a required field empty and select **[!UICONTROL Next]**. The Wizard should remain on the current step and display the field's validation message. Enter a valid value and confirm that navigation succeeds.
1. If custom code must validate one step, resolve that panel with `guideBridge.resolveNode(qualifiedName)` and call the panel's `validate()`. Core Components `guideBridge.validate()` validates the whole form, not a supplied panel path.

### Custom navigation stops working after minification

1. Inspect the browser Console and Network panels. Confirm that the custom client library loads successfully and identify the first JavaScript error. Compare the development and production bundles before changing minifier settings.
1. Wrap private helpers in one scope and explicitly expose only the methods other scripts call through `window.myprojectWizardNav`. Do not rely on a top-level declaration becoming a browser global after bundling.
1. Keep property-name mangling disabled unless the project has a complete reservation strategy for every external API it uses. Do not treat `mangle.reserved` as protection against property renaming or unused-code removal.
1. Integrate the client library through the form container's **[!UICONTROL Client library category]**. Follow [Using client-side libraries](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/implementing/developing/full-stack/clientlibs) for deployment rather than replacing the project's build configuration with the sample fragment.
1. Build with the project's production settings. Confirm that the public helpers remain callable, then repeat required-field validation and step/tab changes on the rendered form. The sample's tab-change observer is custom integration code, not a built-in GuideBridge navigation event.

## Code samples

Use the following client library files to expose the step-validation helper.

>[!BEGINTABS]

>[!TAB .content.xml]

Path: `ui.apps/src/main/content/jcr_root/apps/myproject/clientlibs/clientlib-wizard-navigation/.content.xml`.

```xml
<jcr:root xmlns:jcr="http://www.jcp.org/jcr/1.0"
    jcr:primaryType="cq:ClientLibraryFolder"
    categories="[myproject.wizard-navigation]"
    allowProxy="{Boolean}true"/>
```

>[!TAB js.txt]

In the same folder, `js.txt` includes the custom script:

```text
#base=js
wizard-navigation.js
```

>[!TAB wizard-navigation.js]

Place this code in the client library's `js/wizard-navigation.js`:

```javascript
(function (window) {
    'use strict';

    function isStepValid(qualifiedName) {
        var bridge = window.guideBridge;
        if (!bridge || !bridge.isConnected()) {
            throw new Error('Adaptive Form is not initialized.');
        }
        var panel = bridge.resolveNode(qualifiedName);
        if (!panel || typeof panel.validate !== 'function') {
            throw new Error('No form panel found: ' + qualifiedName);
        }
        return panel.validate().length === 0;
    }

    window.myprojectWizardNav = {
        isStepValid: isStepValid
    };
}(window));
```

>[!ENDTABS]

Call the helper after the form is initialized:

```javascript
window.myprojectWizardNav.isStepValid(
    '$form.applicationWizard.personalDetails'
);
```

## Get the sample

[Download the project source](/help/forms/assets/wizard-and-tabs-navigation-source.zip).

The ZIP contains a client library and integration instructions, not a complete AEM project or an installable content package. Replace the sample namespace, category, and panel qualified name with your project's values. The full script includes the tab-change observer; the article shows only its step-validation helper.

## See also

[Terser minifier options](https://terser.org/docs/options/)

---
title: Troubleshoot custom Adaptive Forms components
description: Learn how to troubleshoot custom Adaptive Forms components that compile but are missing from the component browser or render blank in AEM Forms as a Cloud Service.
feature: Adaptive Forms, Core Components
role: Developer
level: Intermediate
badgeSaas: label="AEM Forms" type="Positive" tooltip="Applies to AEM Forms."
hide: true
---

# Troubleshoot custom Adaptive Forms components {#troubleshoot-custom-adaptive-forms-components}

A custom Adaptive Forms component needs a Sling Model and a matching component definition in your project. Use this checklist when a new component compiles but is unavailable or renders blank in Adobe Experience Manager (AEM) Forms as a Cloud Service.

## Issue

A custom component does not appear in the component browser, or it renders blank after being added to an Adaptive Form based on Core Components. Java compilation and model getter tests alone do not confirm that the component is deployed, allowed in the template, or correctly integrated with the form runtime.

## Cause

The Sling Model's `resourceType` must match the component definition's path below `/apps`. Adding the `@Model` and `@Exporter` annotations does not create that definition, its HTL rendering script, or its authoring dialog. If the definition is missing or the paths differ, completing the Java implementation is not enough to make the component usable.

Editor availability is a separate check: the component must belong to a visible component group and be allowed by the template policy. If the component renders its markup but the widget is blank, check whether its client library loads and initializes at the correct time.

## Resolution

1. Confirm that the deployed Java bundle is active and registers the model. Match its `resourceType` exactly to the project component path below `/apps`, for example `myproject/components/form/starrating/v1/starrating`.
1. Check that the deployed component folder contains a `cq:Component` definition, an HTL script that uses the public model interface, and an authoring dialog. [Inherit from the appropriate Core Components base](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/customize-adaptive-forms-core-components) rather than modifying `/apps/core`.
1. [Allow the component in the form template's policy](/help/sites-cloud/authoring/page-editor/templates.md#allowed-components) and check its `componentGroup`. A dot-prefixed group hides components from the component browser.
1. Load the project's client library through the form container's **[!UICONTROL Client library category]**. See the [form container's Basic tab](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/adaptive-forms-components/form-container#basic-tab). Ensure initialization also works when the script loads after `DOMContentLoaded`. For a custom input, implement and test value binding, validation, and keyboard interaction; rendering a widget alone is not sufficient.
1. Request the form container's `.model.json`. Check the custom item's `:type`, field type, label, authored properties, and expected JSON structure. Test default and customized configurations, and detect properties exported in unintended locations. Include a full JSON-export comparison alongside model getter tests. See [Enabling JSON Export for a Component](/help/implementing/developing/components/enabling-json-exporter.md).

## Code samples

These excerpts illustrate the matching resource type, project-owned component definition, and public interface used by HTL. Replace `myproject` with your application ID and implement the remaining authoring and runtime integration in your project.

>[!NOTE]
>
>These snippets illustrate component wiring, not a complete rating field. Implement and test runtime initialization, form-value binding, validation, keyboard interaction, and the JSON export contract before production use.

>[!BEGINTABS]

>[!TAB Sling Model registration]

The implementation methods are omitted from this registration excerpt.

```java
@Model(adaptables = { SlingHttpServletRequest.class, Resource.class },
    adapters = { StarRating.class, ComponentExporter.class },
    resourceType = StarRatingImpl.RESOURCE_TYPE)
@Exporter(name = ExporterConstants.SLING_MODEL_EXPORTER_NAME,
    extensions = ExporterConstants.SLING_MODEL_EXTENSION)
public class StarRatingImpl extends AbstractFieldImpl implements StarRating {
    public static final String RESOURCE_TYPE =
        "myproject/components/form/starrating/v1/starrating";
}
```

>[!TAB Component definition]

Path: `ui.apps/src/main/content/jcr_root/apps/myproject/components/form/starrating/v1/starrating/.content.xml`.

The component folder's path relative to `/apps`, `myproject/components/form/starrating/v1/starrating`, matches the Java resource-type constant.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:jcr="http://www.jcp.org/jcr/1.0"
    xmlns:sling="http://sling.apache.org/jcr/sling/1.0"
    jcr:primaryType="cq:Component"
    jcr:title="Star Rating (v1)"
    componentGroup="myproject-adaptiveform"
    sling:resourceSuperType="core/fd/components/form/base/v1/base"/>
```

>[!TAB HTL interface]

This illustrates adapting the public interface, not widget rendering or runtime binding.

```html
<sly data-sly-use.starrating="com.myproject.core.models.form.StarRating"></sly>
```

>[!ENDTABS]

## See also

[Customize Adaptive Forms Core Components](https://experienceleague.adobe.com/en/docs/experience-manager-core-components/using/adaptive-forms/customize-adaptive-forms-core-components) 

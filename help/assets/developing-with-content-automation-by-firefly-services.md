---
title: Developing with Content Automation by Firefly Services
description: Developing with Content Automation by Firefly Services in Adobe Experience Manager Assets.
role: Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Developing with Content Automation by Firefly Services {#developing-with-content-automation-by-firefly-services}

This article provides information for developers of [!DNL Assets] as a [!DNL Cloud Service], who want to develop code leveraging Adobe Creative Cloud APIs provided by the [Content Automation by Firefly Services](/help/assets/cc-api-integration.md) add-on. The add-on provides access to 7 creative operations powered by the [Adobe Photoshop API V2](https://developer.adobe.com/firefly-services/docs/photoshop/) that can be executed on content from [!DNL Assets].

## Prerequisites {#prerequisites}

The following prerequisites are required for creating custom code (custom Asset Compute workers) leverating creative operations provided by the Content Autoamtion by Firefly Services add-on.

* Experience Manager as a Cloud Service Assets program
* [Content Automation by Firefly Services](/help/assets/cc-api-integration.md) add-on to [!DNL Assets] deployed to the Assets program in Cloud Manager. The add-on provides access to the [Photoshop API V2](https://developer.adobe.com/firefly-services/docs/photoshop/) in the [Adobe Developer](https://developer.adobe.com/) console. 
* [Adobe AppBuilder](https://developer.adobe.com/app-builder/)

Note that the Photoshop API V2 is also available via other Adobe products, including [Adobe Firefly Services](https://developer.adobe.com/firefly-services/docs/guides/). 

>[!NOTE]
>
> Photoshop API V2 requires special set up for authentication with the Content Automation by Firefly Services add-on. When you are ready to start developing, please create a support ticket requesting assistance with the authentication setup. 

## Developer guides and examples {#developer-guides-examples}

You can follow the AppBuilder guide on [building a custom Asset Compute worker](https://developer.adobe.com/app-builder/docs/resources/custom-asset-compute-worker/) to understand the foundations of this extensibility point. 

[Adobe Photoshop API V2](https://developer.adobe.com/firefly-services/docs/photoshop/) provides guides, tutorials and the API reference documentation to help you started with accessing the API operations as a part of your Asset Compute custom worker code. 

>[!NOTE]
>
> Photoshop API V2 is a replacement for the initial Photoshop API V1 implementation, which is no longer available. Some developer examples no longer apply, including this example [custom worker code]((https://github.com/adobe/asset-compute-example-workers/tree/master/ga-aio-projects/worker-cc-photoshop)). 

## API operations available {#api-operations-available}

As a part of the [Content Automation by Firefly Services](/help/assets/cc-api-integration.md) add-on, developers have access to seven API operations provided by the [Adobe Photoshop API V2](https://developer.adobe.com/firefly-services/docs/photoshop/). Please refer to the table below for details. 

| **Photoshop API operation** | **Capability**                                                                              | **Photoshop API documentation**                                                                                                                                                          | **Photoshop API endpoint**                                                                                                                                                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Execute Photoshop Action    | Executes Photoshop Actions Workflow file against a PSD, JPEG, PNG, or TIFF                  | [Execute Actions guide](https://developer.adobe.com/firefly-services/docs/photoshop/guides/execute-actions/)               | [v2/executeActions](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/executeActions)                        |
| Create Mask                 | Isolate a subject of interest in an image (people, objects, etc) and generate an image mask | [Remove Background guide](https://developer.adobe.com/firefly-services/docs/photoshop/guides/remove-background/)           | [v2/removeBackground](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/removeBackground)<br>mode=mask   |
| Remove Background           | Isolate the subject of interest in an image and remove the background                       | [Remove Background guide](https://developer.adobe.com/firefly-services/docs/photoshop/guides/remove-background/)           | [v2/removeBackground](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/removeBackground)<br>mode=cutout |
| Replace Smart Object        | Replace Smart Object in a PSD                                                               | [Smart Object guide](https://developer.adobe.com/firefly-services/docs/photoshop/guides/workflows/smart_object/) | [v2/createComposite](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/createComposite), [v2/generate-manifest](https://developer.adobe.com/firefly-services/docs/photoshop/guides/photoshop-v2/manifest-response-reference)                     |
| Apply Presets               | Apply the Lr presets to an image                                                            |  [Photoshop API v2 documentation](https://developer.adobe.com/firefly-services/docs/photoshop/)                                                                                                                                                                                        | [v2/edit](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/edit)<br>edits=presets                       |
| Auto Straighten             | Auto-straighten an image                                                                    |  [Photoshop API v2 documentation](https://developer.adobe.com/firefly-services/docs/photoshop/)                                                                                                                                                                                        | [v2/edit](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/edit)<br>edit=autoStraighten                 |
| Auto Tone                   | Apply autotone to an image                                                                  |  [Photoshop API v2 documentation](https://developer.adobe.com/firefly-services/docs/photoshop/)                                                                                                                                                                                        | [v2/edit](https://developer.adobe.com/firefly-services/docs/photoshop/api/photoshop-v2/#operation/edit)<br>edit=autoTone                       |

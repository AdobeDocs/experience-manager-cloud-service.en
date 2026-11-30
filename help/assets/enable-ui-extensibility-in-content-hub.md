---
title: Enable UI extensibility in [!DNL Content Hub]
description: Learn about the UI extensibility capability of [!DNL Content Hub]. Extend Content Hub by integrating custom business workflows using Adobe App Builder.
feature: App Builder
role: User, Developer
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets."
exl-id: 7b4d9a21-6c83-4f05-a2e7-91d6c0f38b54
---

# Enable UI extensibility in [!DNL Content Hub] {#content-hub-ui-extensibility}

[!DNL Content Hub] supports UI extensibility, enabling organizations to integrate custom business workflows directly into the Content Hub experience. Using Adobe App Builder, developers can add custom UI components that enable users to perform business-specific actions without leaving Content Hub.

You can add custom extensions to different areas of the [!DNL Content Hub] interface. [!DNL Content Hub] supports the following extension points:

* **Asset Card**
* **Collection Card**
* **Asset Details**
* **Bulk Action Bar**

>[!IMPORTANT]
>
>* Adobe App Builder is required to build and deploy UI extensions for Content Hub.
>* The App Builder skills for AI coding assistants support [!DNL Content Hub] UI extensions. You can use them to scaffold, build, test, and deploy extensions for all the extension points listed above.

To learn how to get started with UI extensibility and build custom extensions, see [Add UI extensions to Content Hub](#add-ui-extensibility-content-hub).

## View UI extensions in [!DNL Content Hub] {#view-ui-extensions}

Within [!DNL Content Hub], UI extensions can be added to the following extension points.

### Asset Card

On an asset card, select the [!UICONTROL More] (...) menu, then select [!UICONTROL Asset label] to open the custom dialog.

![Asset card showing the Asset label option](assets/asset-label.png)

The custom dialog displays the resource type and resource ID for the selected resource.

### Collection Card

On a collection card, select the [!UICONTROL More] (...) menu, then select [!UICONTROL Collection label] to open the custom dialog.

![Collection card showing the Collection label option](assets/collection-label.png)

### Asset Details

Open an asset and navigate to the Asset Details page. Select the **Asset Details Extension Tab** icon to open the UI extension.

![Asset Details page showing the Asset Details Extension Tab](assets/asset-details-extension-tab.png)

### Bulk Action Bar

Select one or more assets to display the Bulk Action Bar, then select [!UICONTROL Custom label] to open the custom dialog.

![Bulk Action Bar showing the Custom label option](assets/selection-bar-custom-label.png)

The custom dialog displays the custom logic you configured in the Extension App.

## Use cases for UI extensibility {#content-hub-ui-extensibility-use-cases}

Organizations can use [!DNL Content Hub] UI extensibility to integrate business-specific workflows into the asset distribution experience.

### Extend asset expiry

Organizations can implement an **Extend Expiry** workflow that allows users to request an extension for assets approaching expiration or that have already expired. Users submit the request through a custom extension panel, and the configured backend workflow routes it to the appropriate approvers.

After submitting the request, users see a confirmation message.

![Confirmation message](assets/configured-message.png)

### Send assets for printing

Organizations can implement a custom **Send to Print** workflow that allows users to initiate print fulfillment directly from [!DNL Content Hub]. Users can select an asset and trigger the custom action from the asset card or select multiple assets and initiate the workflow from the Bulk Action Bar. The configured backend can then process the request according to the organization's print fulfillment process.

## Prerequisites for adding the extensibility component {#content-hub-prerequisites}

Fulfil the following requirements before building UI extensions for [!DNL Content Hub]:

* Access to [!DNL Content Hub].
* Access to Adobe App Builder.
* Entitlement to Developer or System Administrator role within the organization.
* Adobe I/O command line tool (AIO CLI) installed on your local machine. This tool is essential for creating and deploying extension projects.
* Good understanding of JavaScript, Node.js, and React technologies.

## Add the UI extensibility component to [!DNL Content Hub] {#add-ui-extensibility-content-hub}

1. See [AEM Assets Content Hub Extensibility](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/) for an overview of UI extensibility and the Adobe App Builder framework. Learn how developers can use JavaScript, Node.js, and React to extend and customize AEM Assets Content Hub using the unified `aem/assets/contenthub/1` extension point.

2. See [Extension Points](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/api/) to understand how the unified `aem/assets/contenthub/1` extension point supports customization across Asset Details, Asset Cards, Collection Cards, and the Selection Bar. Learn how to add custom panels to Asset Details and actions to Asset Cards, Collection Cards, and the Selection Bar.

3. See [Common Concepts in Creating Extensions](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/api/commons/) to understand extension configuration, registration, and communication between UI extensions and Content Hub. Explore the `register()` and `attach()` methods and the common host APIs available for authentication, repository discovery, toast messages, localization, and modal dialogs.

4. Use the [AEM Assets Content Hub sample application](https://github.com/adobe/aem-uix-examples/tree/main/aem-assets-contenthub-sample) as a starting point for developing Content Hub UI extensions. Explore the sample project to understand how to implement extensions using the unified Content Hub extension point.

5. Follow the [Step-by-Step Extension Development](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/extension-development/) guide to create your first Content Hub UI extension. Learn how to create an App Builder project in Adobe Developer Console, configure the local development environment, initialize the extension using the AIO CLI, implement extension components, test the extension locally and on the Stage workspace, and submit it for production approval.

6. See [Code Generation](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/code-generation/) to learn how to generate the starter project using the AEM Assets Content Hub sample application and AIO CLI. Follow the instructions to select your organization, project, and workspace, initialize the project, configure the extension, and build and test it.

7. For guidance on resolving development and testing issues, see [Troubleshooting](https://developer.adobe.com/uix/docs/services/aem-assets-content-hub/debug/). Learn how to run extensions locally using `aio app dev` or `aio app run`, configure the local extension endpoint, accept the development certificate, and load the extension in Content Hub using the `devMode`, `ext`, and `repo` URL parameters. The guide also covers common issues related to extension registration, deployment, and authentication.

### Build the extension with App Builder skills {#build-with-app-builder-skills}

[!DNL Content Hub] UI extensions are supported by the App Builder skills. The skills guide your AI coding assistant through creating, testing, and deploying an extension that uses the `aem/assets/contenthub/1` extension point. This single extension point covers the Asset Card, Collection Card, Asset Details, and Bulk Action Bar extension points.

1. Install the App Builder skills from the [Adobe Skills repository](https://github.com/adobe/skills). For the installation options, see the repository README.

2. Describe the extension you want to build. For example: "Build a Content Hub extension that adds an Extend Expiry panel to Asset Details."

3. The skills scaffold the project from the [!DNL Content Hub] sample app by running `aio app init --repo adobe/aem-uix-examples/aem-assets-contenthub-sample`, and then customize it for your use case:
   * Set the extension ID.
   * Restrict the extension to specific delivery repositories by populating `allowedRepos`.
   * Keep only the extension points you need.

4. Run `aio app run` to start the extension locally. Open the following URL in your browser to test it in [!DNL Content Hub], replacing `<delivery-repo>` with your [!DNL Content Hub] delivery host:

   `https://experience.adobe.com/?devMode=true&ext=https://localhost:9080&repoId=<delivery-repo>#/assets/contenthub/`

5. Deploy the extension to the Stage or Production workspace. To make the extension available to your organization, submit it for approval in Adobe Developer Console. An organization administrator then approves it in MyExchange.
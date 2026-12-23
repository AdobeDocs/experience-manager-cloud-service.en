---
title: Configure the Translation Connector (AEM Sites)
description: Learn how to connect AEM to a translation service.
index: true
hidefromtoc: 'no'
exl-id: d1a3eb42-e9e4-4118-9ff7-7aab5519cf0d
solution: Experience Manager Sites
feature: Translation
role: Admin
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Configure the Translation Connector {#configure-connector}

Learn how to connect AEM to a translation service.

## The Story So Far {#story-so-far}

In the previous document of the AEM Sites translation journey, [Get started with AEM Sites translation](learn-about.md) you learned how to organize your content and how AEM's translation tools work and you should now:

* Understand the importance of content structure to translation.
* Understand how AEM stores content.
* Be familiar with AEM's translation tools.

This article builds on those fundamentals so you can take the first configuration step and set up a translation service, which you will use later in the journey to translate your content.

## Objective {#objective}

This document helps you understand how to set up an AEM connector to your chosen translation service. After reading you should:

* Understand the important parameters of the Translation Integration Framework in AEM.
* Be able to set up your own connection to your translation service.

## The Translation Integration Framework {#tif}

AEM's Translation Integration Framework (TIF) integrates with third-party translation services to orchestrate the translation of AEM content. It involves three basic steps.

1. Connect to your translation service provider.
1. Create a Translation Integration Framework configuration.
1. Associate the configuration with your content.

The following sections describe these steps in more detail.

## Connecting to a Translation Service Provider {#connect-translation-provider}

The first step is to choose which translation service you want to use. There are many choices for human and machine translation services available to AEM. Most providers offer a translator package to be installed. See the [Additional Resources](#additional-resources) section for a selection of options available.

To use a large language model as your translation service, see [Configuring AI Translation Integration](/help/sites-cloud/administering/translation/ai-translation-integration.md).

>[!NOTE]
>
>The translation specialist is generally responsible for choosing which translation service to use, but the administrator typically is responsible for installing the required translation connector package.

For the purposes of this journey, we use the Microsoft Translator which AEM provides with a trial license out-of-the-box. See the [Additional Resources](#additional-resources) section for more information about this provider.

If you choose another provider your administrator must install the connector package as per the instructions provided by the translation service.

>[!NOTE]
>
>Using the out-of-the-box Microsoft Translator in AEM does not require additional setup and works as-is without additional connector configuration.
>
>If you choose to use the Microsoft Translator connector for testing purposes, you do not need to carry out the steps in the next two sections: [Creating a Translation Integration Configuration](#create-config) and [Associate the Configuration with Your Content](#associate). However you are advised to read them so that you are familiar with the steps for when you need to configure your preferred connector.
>
>The trial license of the Microsoft Translator connector is not intended for production purposes and if you decide to license it, the system administrator must follow the steps detailed in the [Additional Resources](#additional-resources) section at the end of this document to configure that license.

## Creating a Translation Integration Configuration {#create-config}

After the connector package for your preferred translation service is installed, you must create a Translation Integration Framework configuration for that service. The configuration includes the following information:

* Which translation service provider to use
* Whether human or machine translation is to be performed
* Whether to translate other content that is associated with the pages such as tags

To create a translation configuration:

1. In the global navigation menu, select **Tools** &gt; **Cloud Services** &gt; **Translation Cloud Services**.
1. Navigate to where you want to create the configuration in your content structure. This is often based on a particular project or can be global.
   * For example, in this case, a configuration could be made globally to apply to all content, or just for the WKND project.

   ![Translation configuration location](assets/translation-configuration-location.png)

1. Select **Create** in the toolbar to create the new configuration.
1. Provide the following information in the fields and then select **Create**.
   1. Select **Configuration Type** in the drop-down. Select **Translation Integration** from the list.
   1. Enter a **Title** for your configuration. The **Title** identifies the configuration in the **Cloud Services** console and in page property drop-down lists.
   1. Optionally, type a **Name** to use for the repository node that stores the configuration.

   ![Create translation configuration](assets/create-translation-configuration.png)

1. Select **Create** and the **Edit Configuration** window appears where you can configure the configuration properties.

1. Because your content is manages as sites, select the **Sites** tab.

![Translation configuration properties](assets/translation-configuration.png)

1. Provide the following information.

   1. **Translation Method** - Select **Machine Translation** or **Human Translation** depending on your translation provider. For the purposes of this journey we assume machine translation.
   1. **Translation Providers** - Select the connector you installed for your translation service from the list.
   1. **Content Category** - Select the most appropriate category to better target the translation (only for machine translation).
   1. **Translate Page Assets** - Select **Using Sites Translation Workflow** to translate the assets associated with the sites pages.
   1. **Translate Component Strings** - Check this to translate component information.
   1. **Translate Tags** - Check this to translate tags that are associated with the page.
   1. **Auto-Execute Translation** - Check this property if you want translations to be automatically sent to your translation service.

1. Select **Save &amp; Close**.

You have now configured the connector to your translation service.

## Associate the Configuration with Your Content {#associate}

AEM is a flexible and powerful tool and supports multiple, simultaneous translation services via multiple connectors and multiple configurations. Setting up such a configuration is beyond the scope of this journey. However this flexibility means that you must specify which connectors and configuration should be used to translate your content by associating this configuration with your content.

To do this, navigate to the language root of your content. For our example purposes this is

```text
/content/<your-project>/en
```

1. Go to the global navigation and go to **Navigation** &gt; **Assets** &gt; **Files**.
1. In the assets console, select the language root to configure and select **Properties**.
1. Select the **Cloud Services** tab.
1. Under **Cloud Service Configurations** in the **Add Configuration** drop-down list, select your connector. It should appear in the drop-down list when you have installed its package as [described previously](#connect-translation-provider).
1. Under **Cloud Service Configurations** in the **Add Configuration** drop-down list, also select your configuration.
1. Select **Save &amp; Close**.

![Select cloud service configurations](assets/select-cloud-service-configurations.png)

## What's Next {#what-is-next}

Now that you have completed this part of the AEM Sites translation journey you should:

* Understand the important parameters of the Translation Integration Framework in AEM.
* Be able to set up your own connection to your translation service.

Build on this knowledge and continue your AEM Sites translation journey by next reviewing the document [Configure translation rules](translation-rules.md), where you learn how to define which content to translate.

## Additional Resources {#additional-resources}

While it is recommended that you move on to the next part of the translation journey by reviewing the document [Configure translation rules](translation-rules.md) the following are some additional, optional resources that do a deeper dive on some concepts mentioned in this document, but they are not required to continue on the journey.

* [Configuring the Translation Integration Framework](/help/sites-cloud/administering/translation/integration-framework.md) - Review a list of selected translation connectors and learn how to configure the Translation Integration Framework to integrate with third-party translation services.
* [Connecting to Microsoft Translator](/help/sites-cloud/administering/translation/connect-ms-translator.md) - AEM provides a trial Microsoft Translation account for testing purposes.

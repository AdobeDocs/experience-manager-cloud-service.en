---
title: Content Automation by Firefly Services for integration with Photoshop API
description: Generate variations of assets using integration with Creative Cloud Photoshop API
contentOwner: AG
feature: Upload, Asset Processing, Publishing, Asset Compute Microservices, Photoshop API
role: User, Admin
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
exl-id: 4cff355e-d12c-44c7-b519-4cc37f49e396
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: f59890ff-de81-47d5-9ef8-7ab2dd10c6c3
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: f901afa4-5613-4581-add5-219fa5f03fb5
    internal-label: Publishing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
---
# Generate variations of assets using [!DNL Adobe Firefly Services] integration {#content-automation}

Content Automation by Firefly Services add-on integrates [!DNL Adobe Experience Manager Assets] as a [!DNL Cloud Service] and [!DNL Adobe Creative Cloud] Photoshop API to creatively process your assets at scale. [!DNL Experience Manager] uses cloud-based [asset microservices](/help/assets/asset-microservices-overview.md) to use the [!DNL Adobe Creative Cloud] features and automate the asset creation and media handling.

To process assets using [!DNL Adobe Photoshop], you do not have to download assets from [!DNL Experience Manager Assets], edit, and upload them again. You create and configure a processing profile in [!DNL Experience Manager] with supported Photoshop and Lightroom operations, apply the profile to a folder, and upload the assets to the folder. Your uploaded assets are reprocessed based on the processing profiles and you get variations of these assets. The consistent and effortless bulk processing saves manual efforts and increases content velocity, that too without the need of superb creative skills. Also, the developers and the partners can extend the asset microservices with direct access to these APIs and include custom logic.

Admins can create processing profiles to automate the following creative operations on their assets:

* **Auto-tone**: Uses artificial intelligence to analyze the contents of the image and intelligently makes light and color corrections based on the unique attributes of the image.

* **Auto-upright**: Uses artificial intelligence to analyze the content of the image and correct skewed perspective in images. For example, to create level horizons.

   ![auto tone](/help/assets/assets/content-automation-autotone.png)

   *Figure: Auto-tone and auto-straighten can help improve skewed images.*

* **Lightroom presets**: Applies a user-defined look to images to achieve a consistent appearance using custom-made presets.

   ![Lightroom preset](/help/assets/assets/content-automation-lrpresets.png)

   *Figure: Adobe Lightroom preset to improve image quality in a consistent way for many images.*

* **Image Cutout**: Uses artificial intelligence to create selection around salient objects and remove background with a single command.

   ![Remove background and cut an image out of a photo](/help/assets/assets/content-automation-backgroundremove.png)

* **Image Mask**: Uses artificial intelligence to create mask around salient objects with a single command.

   ![Mask an image using AI](/help/assets/assets/content-automation-mask.png)

* **Photoshop Actions**: Applies a series of [!DNL Adobe Photoshop] tasks to a file or a batch of files.

   ![Photoshop actions](/help/assets/assets/content-automation-psactions.png)

* **Smart Object Replacement**: Does personalization at scale by allowing you to swap images while retaining all effects and adjustment applied within a PSD file.

   ![Replace objects smartly](/help/assets/assets/content-automation-objectreplace.png)

## Enable Content Automation by Firefly Services for AEM as a Cloud Service program {#enable-content-automation}

To enable the Content Automation by Firefly Services add-on for AEM as a Cloud Service program using Cloud Manager:

 1. Contact your account representative to license the Content Automation by Firefly Services add-on.
 1. Access Cloud Manager and switch to your organization using the organization selector.
 1. Click **[!UICONTROL Add Program]** and specify a program name.
 1. Click **[!UICONTROL Continue]**.
 1. Expand **[!UICONTROL Assets]** and select **[!UICONTROL Content Automation by Firefly Services]**.
 1. Click **[!UICONTROL Create]**.
 1. Run the pipeline to [deploy the changes to Cloud Manager](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/deploy-code.html).

 If you need to add Content Automation by Firefly Services add-on to an existing AEM as a Cloud Service program in Cloud Manager:

   1. Click ... on the program card.

   1. Select **[!UICONTROL Edit Program]** and then select **[!UICONTROL Solutions & Add-ons]** tab.

   1. Expand **[!UICONTROL Assets]** and select **[!UICONTROL Content Automation by Firefly Services]**.
   1. Click **[!UICONTROL Update]**.
   1. Run the pipeline to [deploy the changes to Cloud Manager](https://experienceleague.adobe.com/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/deploy-code.html).

>[!NOTE]
>
> Content Automation by Firefly Services is a new add-on, superseding the previous "Content Automation" add-on. It provides the equivalent functionality (the seven creative operations supported). Customers who licensed the previous add-on can continue using it and are encouraged to update to the new add-on upon renewal. Get in touch with your Adobe representative to learn more.

## Use a processing profile to edit your creative assets in bulk {#process-assets}

To use processing profiles to automatically create variations, follow these steps:

1. Navigate to **[!UICONTROL Tools]** > **[!UICONTROL Assets]** > **[!UICONTROL Processing Profiles]**.

1. Select **[!UICONTROL Create]**, and specify a **[!UICONTROL Name]**.

1. Select the **[!UICONTROL Creative]** tab, specify the output folder, select **[!UICONTROL Add New]** to add a creative configuration.

1. Provide **[!UICONTROL Rendition Name]** (or output name), **[!UICONTROL Extension]** (or file type), select **[!UICONTROL Quality]** (or output parameters), select **[!UICONTROL Includes]** and **[!UICONTROL Excludes]** MIME type lists (or input asset filter), and select the required creative operation.

   ![[!UICONTROL Creative] tab in [!UICONTROL Processing Profile]](assets/creative-processing-profile.png)

1. Some operations require extra parameters (asset). Provide values for these extra parameters, if necessary.

1. Add more creative operations as a part of the same processing profile or Save the profile.

1. Apply the processing profile to a folder. On a folder's **[!UICONTROL Properties]** page, select **[!UICONTROL Asset Processing]**, and select the processing profile to apply.

After you apply the processing profile to a DAM folder, all the assets uploaded or updated in this folder execute the defined operations in addition to the standard processing. The subfolders inherit the same profiles as applied on the parent folders. Users can override this inheritance.

To reprocess existing assets, select **[!UICONTROL Reprocess]** option, and then select the required processing profile. This executes creative operations defined in the profile on the assets you selected.

![Reprocess assets with a processing profile](assets/content-automation-reprocess.png)

*Figure: Reprocess existing assets with creative processing profiles*

## Tips and limitations {#limitations-best-practices}

* [!DNL Experience Manager] limits the asset processing to 300 requests per minute per environment and 700 requests per minute per organization.
* File size is limited to 4 GB for [!DNL Adobe Photoshop] API operations, and 1 GB for [!DNL Adobe Lightroom] operations.
* PDF renditions of Microsoft Office documents (".docx", ".doc", ".ppt", ".pptx", ".xls", ".xlsx") are limited to files 100MB or less.
* Video transcoding is limited to input files 15GB or less.

**See also**

* [Translate Assets](/help/assets/translate-assets.md)
* [Assets HTTP API](/help/assets/mac-api-assets.md)
* [Assets supported file formats](/help/assets/file-format-support.md)
* [Search assets](/help/assets/search-assets.md)
* [Connected assets](/help/assets/use-assets-across-connected-assets-instances.md)
* [Asset reports](/help/assets/asset-reports.md)
* [Metadata schemas](/help/assets/metadata-schemas.md)
* [Download assets](/help/assets/download-assets-from-aem.md)
* [Manage metadata](/help/assets/manage-metadata.md)
* [Manage Dynamic Media templates](/help/assets/dynamic-media/manage-dynamic-media-templates.md)
* [Manage reports in Assets view](/help/assets/manage-reports-assets-view.md)
* [Search facets](/help/assets/search-facets.md)
* [Manage collections](/help/assets/manage-collections.md)
* [Bulk metadata import](/help/assets/metadata-import-export.md)
* [Publish Assets to AEM and Dynamic Media](/help/assets/publish-assets-to-aem-and-dm.md)

>[!MORELIKETHIS]
>
>* [Developing with Content Automation by Firefly Services](/help/assets/developing-with-content-automation-by-firefly-services.md).
>* [Configure and use asset microservices via processing profiles](/help/assets/asset-microservices-configure-and-use.md).
>* [Integrate [!DNL Experience Manager] with [!DNL Creative Cloud]](/help/assets/aem-cc-integration-best-practices.md).
>* [Asset ingestion and processing with asset microservices: An overview](/help/assets/asset-microservices-overview.md).

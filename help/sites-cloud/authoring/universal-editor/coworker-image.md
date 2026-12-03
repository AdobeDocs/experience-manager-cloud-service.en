---
title: Updating images in the Universal Editor with Coworker
description: Learn how content authors can use Coworker within the Universal editor to find and replace images.
---

# Updating images in the Universal Editor with Coworker {#universal-editor-image-update-coworker}

Content authors can use [Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows) within the Universal Editor to find and replace an image in a selected component. Coworker updates the selected component with the AEM Assets delivery URL.

Before using this functionality, [the site administrator must update the site's client-side scripts](/help/implementing/universal-editor/coworker-image.md) for AEM Assets delivery URLs to render as images on the EDS site.

## Replace and transform an image using Coworker {#replace-transform}

Use Coworker to find and replace images or request a different rendition of an image.

1. Open a page in the Universal Editor.
1. Select the image component you want to update.
1. Open the Coworker side panel.
       ![Screenshot of an image component selected in the Universal Editor](/help/assets/assets/coworker-image-update-01.png)

1. Ask Coworker to find suitable images. For example:

   `find some approved coffee images`

   You can also search for unapproved assets. For example:

   `find some unapproved coffee images`

   For more information, see [Content Discovery Agentic Capabilities.](/help/ai-in-aem/agentic-capabilities/content-advisor/discovery/use-cases.md)

      ![Screenshot of the Coworker side panel in the Universal Editor](/help/assets/assets/coworker-image-update-02.png)

      >[!NOTE]
      >
      >When Coworker replaces an image with an unapproved asset, it uses the asset's author DAM path instead of a delivery URL. The image appears in the Universal Editor, but you must approve the asset in AEM before it appears on the published page.

1. Review the images returned by Coworker and ask it to replace the selected image using the chosen asset. For example:

   `Replace the selected image with this approved asset using its delivery URL`

   ![Screenshot of Coworker finding and selecting an AEM Assets image](/help/assets/assets/coworker-image-update-03.png)

   Alternatively, select the folder icon to browse assets in AEM Assets and choose an image. The selected asset's URL is added to the image field.

1. Request a different rendition of the selected image from Coworker. For example:

    `Create a square rendition of it.`

   For more information, see [Content Optimization Agentic Capabilities.](/help/ai-in-aem/agentic-capabilities/content-advisor/content-optimization/use-cases.md)

1. If prompted, allow Coworker to use the `updateContent` tool to update the selected component.

   ![Screenshot of the updateContent permission prompt](/help/assets/assets/coworker-image-update-04.png)

1. Confirm that the new image appears in the selected component in the Universal Editor.

   ![Screenshot of the updated image in the Universal Editor](/help/assets/assets/coworker-image-update-05.png)

1. Select Publish in the Universal Editor to publish the updated page.

## Verify the image update {#verify}

Confirm that:

* The selected component displays the replacement image in the Universal Editor.
* The component uses the AEM Assets delivery URL for approved assets or the author DAM path for unapproved assets.
* The change is saved in the Universal Editor before publishing the page.

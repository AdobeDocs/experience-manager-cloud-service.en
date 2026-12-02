---
title: Edit videos
description: Edit videos using [!DNL Adobe Express] powered options and save updated videos as versions.
role: User
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
exl-id: 42b25935-e2ff-444f-97c8-b4ed56f3ef9e
feature: Best Practices, Video, Interactive Videos
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Edit videos in [!DNL Assets view] {#edit-videos}

Creating variations of video content is easy for Assets users with the embedded [!DNL Adobe Express] quick actions for video. Quick actions in [!DNL Assets view] powered by [!DNL Adobe Express] provides user-friendly video editing options including crop video, resize video, trim video, and convert video to GIF.

To edit a video, go to the details of the video and click [!UICONTROL Edit Video]. Alternatively, select the asset and click details then click ![scissors](assets/do-not-localize/cut.svg) icon available in the right pane. After editing a video, you can save the new video as a new version or as a new asset.

## Prerequisites {#prerequisites}

Entitlements to access [!DNL Adobe Express] and at least one environment within AEM Assets. The environment can be any of the repositories within [!DNL Assets as a Cloud Service] or [!DNL Assets view].

## Edit videos using Adobe Express {#edit-video-using-express}

Transforming a video into a perfect size and orientation is easy using embedded [!DNL Adobe Express] quick actions.

>[!NOTE]
>
>Video Quick Actions also support assets with read-only access. The **Save as New Version** option is disabled if you do not have write access to the asset or permission to update its history. In this case, you can save the edited result only as a new asset.

### Crop video {#crop-video-using-express}

You can eliminate unwanted parts from the video using embedded [!DNL Adobe Express] quick actions. To do this, execute the steps below:

1. Select a video and click **[!UICONTROL Edit]**.
2. Click **[!UICONTROL Crop Video]** from the quick actions available in the left pane.
3. Drag the handles on the corners of the video to create your desired crop; or choose among the existing screen sizes as desired.
4. You can choose to mute or unmute the video. 
5. Click **[!UICONTROL Apply]**.
   ![crop video with Adobe Express](assets/adobe-express-crop-video.png)
   
    The cropped video is available for download. You can either save the edited asset as a new version of the same asset or save it as a new asset. ![Save video with Adobe Express](assets/adobe-express-save-video.png)

### Resize video {#resize-video-using-express} 

Final video content in the DAM often needs to be resized for distribution to specific channels. [!DNL Assets view] lets you easily resize video to fit the dimensions required by common social channels and you can also resize to custom resolutions. To resize the video using [!DNL Assets view], execute the steps below:

1. Select a video and click **[!UICONTROL Edit]**.
2. Click **[!UICONTROL Resize Video]** from the quick actions available in the left pane.
3. Select the appropriate dimensions from the social media platform under **[!UICONTROL Resize for the]** drop-down list. Alternatively, drag the handles on the corners of the video to create your desired crop.
4. Scale the video, if required, using the **[!UICONTROL Video Scale]** field.
5. You can choose to mute or unmute the video.
6. Click **[!UICONTROL Apply]** to apply your changes.
   ![Video resizing with Adobe Express](assets/adobe-express-resize-video.png)

Your resized video is available for download. You can either save the edited asset as a new version of the same asset or save it as a new asset.

### Trim video {#trim-video-using-express}

If you need to use a clip of a larger video, you can use the **[!UICONTROL Trim Video]** function to select and trim a section of the video. Perform the steps below:

1. Select a video and click **[!UICONTROL Edit]**.
2. Click **[!UICONTROL Trim Video]** from the quick actions available in the left pane.
3. Specify the start and end time of the video to trim a particular part of it. Alternatively, drag the handles on the corners of the video to create your desired trim.
4. Select the appropriate dimensions from the **[!UICONTROL Size]** drop-down list. 
5. You can choose to mute or unmute the video.
6. Click **[!UICONTROL Apply]** to apply your changes.
   ![Video resizing with Adobe Express](assets/adobe-express-trim-video.png)

Your trimmed video is available for download. You can either save the edited asset as a new version of the same asset or save it as a new asset.

### Convert video to GIF {#convert-mp4-to-gif-using-express}

You can quickly convert an MP4 video into a GIF format using Adobe Express. Execute the following steps:

1. Select a video and click **[!UICONTROL Edit]**.
2. Click **[!UICONTROL Convert to GIF]** from the quick actions available in the left pane.
3. Select the appropriate file size based on the desired quality. Additionally, choose the orientation of landscape, portrait, or square.
4. Drag the handles on the corners of the video to create your desired crop.
5. Click **[!UICONTROL Apply]**.

    ![Convert video to GIF with Adobe Express](assets/adobe-express-convert-video-to-gif.png)

Your video is available in GIF format for download. You can either save the edited asset as a new version of the same asset or save it as a new asset.

## Limitations {#limitations-video-adobe-express}

* Only videos in the MP4 format are supported for editing.

* The maximum source file size supported is 1GB.

* Supported videos are larger than 46 pixels and smaller than 3840 pixels on any side.

* The supported Web browsers are Google Chrome, Firefox, Safari, and Edge.

* The functionality cannot be opened in an incognito mode of a web browser.

### Next Steps {#next-steps}

* Provide product feedback using the [!UICONTROL Feedback] option available on the Assets view user interface.

* Provide documentation feedback using [!UICONTROL Edit this page] ![edit the page](assets/do-not-localize/edit-page.png) or [!UICONTROL Log an issue] ![create a GitHub issue](assets/do-not-localize/github-issue.png) available on the right sidebar.

* Contact [Customer Care](https://experienceleague.adobe.com/?support-solution=General#support).

>[!MORELIKETHIS]
>
>* [Edit images in Assets view](edit-images-assets-view.md)
>* [Preview of an asset](navigate-assets-view.md)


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


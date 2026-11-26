---
title: Export metadata from Assets View
description: Learn how to export asset metadata as a CSV file in Assets View.
solution: Experience Manager
product: experience-manager
feature: Assets View
exl-id: 
---

# Export metadata from Assets View

Export asset metadata at the folder level in Assets View as a CSV file. The export runs as an asynchronous job in the background, allowing you to continue working while the file is generated. Processing time depends on the number of assets in the folder.

1. In Assets View, select the folder containing the assets whose metadata you want to export.

1. In the action bar, select **[!UICONTROL More actions]** (...) > **[!UICONTROL Export Metadata]**.

   ![Select a single folder in Assets View](assets/select-folder-assets-vieW.png)

1. In the **[!UICONTROL Export Metadata]** dialog, enter a name in **[!UICONTROL CSV File Name]**.

1. To include assets from subfolders, select **[!UICONTROL Include assets in sub-folders]**.

1. Select **[!UICONTROL Start Now]** to run the export immediately, or **[!UICONTROL Schedule for later]** to schedule it.

1. Under **[!UICONTROL Select properties to be exported]**, select the metadata properties to include. The default selection is **[!UICONTROL All]**.

   ![Export Metadata dialog showing the file name, subfolder option, scheduling options, and property selection](assets/export-metadata-dialog-assets-view.png)

1. Select **[!UICONTROL Export]** to submit the job. A notification confirms that the metadata export is in progress.

1. Select **Go to Jobs** in the notification to track the export. You can also access the job by selecting **Asynchronous Jobs** in the left navigation.

    ![metadata submit job](assets/metadata-new.png)

1. Download the generated CSV file by selecting the download link on the completed job card.

   ![Asynchronous Jobs page showing the metadata export job and its status](assets/asynchronous-jobs-metadata-export.png)
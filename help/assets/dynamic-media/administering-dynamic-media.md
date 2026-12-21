---
title: Set up Dynamic Media
description: To set up Dynamic Media, you must configure Dynamic Media and manage image and viewer presets.
mini-toc-levels: 3
contentOwner: Rick Brough
feature: Configuration,Viewer Presets,Image Presets,Dynamic Media
role: Admin,User
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
exl-id: 83b70b17-7ee3-41cb-be90-c92ca161660e
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Set up Dynamic Media {#setting-up-dynamic-media}

{{work-with-dynamic-media}}

[Dynamic Media](https://business.adobe.com/products/experience-manager/assets/dynamic-media.html) helps you manage assets by delivering rich visual merchandising and marketing assets on demand, automatically scaled for consumption on web, mobile, and social sites. Using a set of primary source assets, Dynamic Media generates and delivers multiple variations of rich content in real time through its global, scalable, performance-optimized network.

<!--
 OBSOLETE UNTIL THE INTEGRATING SCENE7 TOPIC GETS A MAJOR UPDATE

>[!NOTE]
>
>This documentation describes Dynamic Media capabilities, which are integrated directly into [!DNL Experience Manager]. If you are using Dynamic Media Classic (previously called Scene7) integrated into [!DNL Experience Manager], see [Dynamic Media Classic integration documentation](/help/sites-cloud/administering/integrating-scene7.md).
>
>See [Dual Use Scenario](/help/sites-cloud/administering/integrating-scene7.md#dual-use-scenario) for times when you may want to use [!DNL Experience Manager] integrated with Dynamic Media Classic along with Dynamic Media.

-->

If you are administering Dynamic Media, the following topics are of interest:

* [Configure Dynamic Media](config-dm.md)
* [Manage Image Presets](managing-image-presets.md)
* [Manage Viewer Presets](managing-viewer-presets.md)
* [Troubleshoot Dynamic Media](troubleshoot-dm.md)

See also the following topics:

* [Video encoding and video profiles](video-profiles.md)
* [Image profiles](image-profiles.md)

>[!NOTE]
>
>**If you are upgrading:**
>
>* After you have Adobe [!DNL Experience Manager] configured and operational, any asset you upload has Dynamic Media automatically enabled (unless your system administrator explicitly disabled it). If you are on an upgraded instance of [!DNL Experience Manager] and are new to Dynamic Media, you must reprocess your assets to enable Dynamic Media. See [Reprocess assets in a folder](/help/assets/dynamic-media/about-image-video-profiles.md#reprocessing-assets).


## One-time DNS update required for Dynamic Media certificate renewals {#dns-update-dynamic-media-certificate-renewals}

If your domain uses a CAA (Certification Authority Authorization) DNS record, you must authorize DigiCert to allow continued renewal of TLS/SSL certificates used by Dynamic Media hostnames.

Add the following CAA record at the root (apex) of your domain:

```
<yourdomain> CAA 0 issue "digicert.com"

```

This update is a one-time change.

You can verify whether a CAA record exists using your DNS provider tools or a [CAA lookup utility](https://caatest.co.uk/).

If a CAA record exists and DigiCert is not authorized, certificate renewal fails when the current certificate expires, which can cause downtime for image and video delivery. If no CAA record exists for your domain, no action is required.

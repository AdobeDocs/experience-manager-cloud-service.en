---
title: Dynamic Media Integration with Adobe Journey Optimizer
description: Learn how Dynamic Media templates in AEM Assets work with Adobe Journey Optimizer and Adobe Coworker to deliver personalized content that stays current at send and open time.
feature: Dynamic Media, Collaboration
role: User
hide: true
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# [!DNL Dynamic Media] integration with [!DNL Adobe Journey Optimizer] {#dynamic-media-journey-optimizer-integration}

[!DNL Dynamic Media] in [!DNL AEM Assets] as a Cloud Service integrates natively with [[!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic) (AJO), so marketers can use approved [!DNL Dynamic Media] assets and templates directly in their email and mobile campaigns. Instead of producing a separate banner for every language, offer, or audience, the design team builds a reusable [!DNL Dynamic Media] template once, and AJO personalizes it for each customer.

[!DNL Dynamic Media] renders each image from a URL on request, which keeps the content connected to [!DNL AEM Assets]. Changes made to an asset in AEM are reflected in AJO content without manual updates, personalized values are applied when a message is sent, and live business data such as prices or availability can refresh when the customer opens the message.

![Dynamic Media integration with Adobe Journey Optimizer banner image](assets/dynamic-media-ajo-banner.png)

## How [!DNL Dynamic Media] and [!DNL Adobe Journey Optimizer] work together {#how-it-works}

The integration connects content creation in [!DNL AEM Assets] with journey orchestration in AJO:

* **[!DNL AEM Assets] manages and renders the content.** Design teams store, approve, and publish images and [!DNL Dynamic Media] templates in [!DNL AEM Assets]. [!DNL Dynamic Media] generates each rendition on the fly from the asset or template URL.
* **AJO selects and personalizes the content.** Marketers browse approved [!DNL Dynamic Media] assets and templates from within the AJO Email Designer and map template parameters to personalization data.
* **[!DNL Dynamic Media] delivers the result.** When a message is sent or opened, [!DNL Dynamic Media] renders the image with the values passed in the URL, so every recipient sees a version tailored to them while the brand design stays consistent.

## Why [!DNL Dynamic Media] templates matter for AJO campaigns {#why-dynamic-media-templates}

Use [[!DNL Dynamic Media] templates](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates), a WYSIWYG template editor, to create real-time customizable templates for your banners and flyers. Add parameters to the image, text, shape, and countdown timer layers of a template, then publish it and use [!DNL Dynamic Media] URLs to reposition and resize each layer and update its content in real time. Templates help you deliver 1:1 personalization, reduce manual effort, keep experiences consistent across channels, and update pricing, discounts, and links without recreating the design.

When you activate a published template natively in AJO, a single design becomes many personalized outputs. The following video demonstrates the end-to-end workflow for a Black Friday travel campaign in four stages.

>[!VIDEO](https://video.tv.adobe.com/v/3510473/?learn=on){transcript=true}

**Create a reusable template in AEM**: The workflow starts in AEM, where the design team imports a layered [!DNL Adobe Photoshop] design. AEM automatically extracts the layers and turns the design into a reusable [!DNL Dynamic Media] template, so the team does not have to rebuild the banner for every request. In the [template editor](/help/assets/dynamic-media/manage-dynamic-media-templates.md), the team adds a countdown timer that matches the design and creates parameters for the elements that change per customer, such as the name, loyalty tier, coupon code, discount, and background image.

The same template can be auto-translated into other languages, such as French and Spanish, in seconds, without recreating the design. After a quick preview, the team publishes the template, which makes it available to marketers in AJO.

**Personalize the template in AJO**: In the AJO Email Designer, marketers drag an [!UICONTROL HTML] component onto the email and use [Content Advisor](/help/assets/integrate-adobe-non-adobe-applications.md) to select the published [!DNL Dynamic Media] template from the [!DNL AEM Assets] repository. When the template is selected, its parameters load automatically, ready to be connected to the data that drives personalization.

Each parameter can draw from a different source, so one template combines campaign content, customer data, and offers. [Content Fragments](/help/assets/content-fragments/content-fragments.md) from AEM supply campaign copy such as the tagline and call to action, [!DNL Adobe Experience Platform] profile attributes supply values such as the first name and loyalty tier, and decision policies supply personalized coupon codes and discounts. External APIs can also feed live business data, such as recommended destinations, prices, and available seats, into the template.

**Simulate and review the personalized email**: Before sending, marketers simulate the email for different customer profiles to confirm that each recipient receives the right content. This lets teams check language, offers, and recommendations for each audience without building separate versions of the email.

In the video, the same template renders in Spanish and French for different profiles, each with its own destination recommendations, coupon code, and discount. Prices and inventory reflect current values from the connected APIs.

**Deliver and keep content current at open time**: After the campaign is sent, values such as the customer's name and assigned offer are applied at send time, while live data refreshes each time the message is opened. If a customer opens the email days later, it shows the latest prices, availability, and recommendations, and the countdown timer reflects the time remaining. This open-time personalization keeps content relevant without resending the campaign.

The same templates also work beyond email. For example, an animated countdown timer template can be used in a mobile push notification. Teams spend less time on repetitive production, launch campaigns faster, and deliver consistent, personalized experiences across email, web, and mobile.

## [!DNL Dynamic Media] templates, AJO, and [!DNL Adobe Coworker] {#dynamic-media-templates-ajo-coworker}

[!DNL Adobe Coworker] adds AI-assisted automation to this workflow. The design team builds a [reusable template](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates#dynamic-media-templates-ajo-coworker) once, and [!DNL Adobe Coworker] builds every variation from it across products, languages, and offers, taking a campaign from a brief to personalized, ready-to-send experiences. The following video demonstrates the workflow in five stages.

>[!VIDEO](https://video.tv.adobe.com/v/3510357/?learn=on){transcript=true}

**Generate content variations from one template**: The workflow starts with a [!DNL Photoshop] template and a CSV file that defines the content variations, such as languages, discounts, coupon codes, and product images. A single prompt to [!DNL Adobe Coworker] specifies where to create the content in AEM and which review tasks to set up.

[!DNL Adobe Coworker] maps the template layers to the CSV inputs, parameterizes them, and generates the variants, such as French and Spanish versions, in parallel along with their preview links. This removes the repetitive work of building each variation by hand.

**Review and approve in [!DNL Adobe Workfront]**: [!DNL Adobe Coworker] automatically creates review tasks in [[!DNL Adobe Workfront]](/help/assets/workfront-integrations.md) for each language, assigns them to the right reviewers, and organizes them for easy tracking. Each task includes the content details and a direct link to the template editor.

Reviewers validate, preview, and publish each variant from [!DNL Workfront], so the team stays in control. After approval, the published variants are available to downstream channels.

**Personalize campaigns at scale in AJO**: With approved templates in place, a simple campaign brief in [!DNL Adobe Coworker] starts a personalized AJO campaign, such as a Black Friday email. [!DNL Adobe Coworker] maps the template parameters to the target audience's profile attributes to personalize elements such as the greeting and product imagery, while API-driven data supplies real-time pricing and availability.

Before sending, [!DNL Adobe Coworker] previews the same email for different customers, so marketers can confirm that each recipient receives content tailored to them.

**Deliver open-time personalization**: Each customer receives an email with a personalized greeting, relevant product imagery, and an exclusive offer. With open-time personalization from [!DNL Dynamic Media] templates, the same email reflects live customer data whenever it is opened.

For example, the promotional price shown in an email can change between opens, while the brand experience stays consistent. Each customer sees the most current offer when they open the message.

**Learn from content-level insights**: [!DNL Adobe Coworker] goes beyond traditional email analytics to surface insights at the individual content level, showing what actually drives customer engagement.

These insights can feed directly into future personalization rules, helping marketers continuously optimize their campaigns and improve each subsequent experience.

>[!NOTE]
>
>To participate in the [!DNL Dynamic Media] templates with AJO in [!DNL Adobe Coworker] co-innovation program, send an email to `dm-beta-feedback@adobe.com`.

## Availability and considerations {#availability-and-considerations}

Keep the following in mind when planning to use [!DNL Dynamic Media] with AJO:

* The integration is available to customers who use [!DNL Dynamic Media] with [!DNL AEM Assets] as a Cloud Service. [Dynamic Media with OpenAPI capabilities](/help/assets/dynamic-media-open-apis-overview.md) must be enabled.
* [!DNL Dynamic Media] templates and text overlay personalization in AJO are available exclusively in [!DNL Dynamic Media] Scene7 mode.
* The dedicated [!UICONTROL Dynamic Media Template] component in [AJO](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic) is in Limited Availability. If your organization does not have access, you can add templates using the [!UICONTROL Image] or [!UICONTROL HTML] component. Contact your Adobe representative for access.
* Customers with subscriptions to the Enhanced Security SKU cannot use any [!DNL Dynamic Media] capabilities, including [!DNL Dynamic Media] templates, on that Cloud Services program.
* For healthcare customers, the integration requires additional add-on offerings.

## See also {#see-also}

* [Manage [!DNL Dynamic Media] templates](/help/assets/dynamic-media/manage-dynamic-media-templates.md)
* [Dynamic Media templates tutorial](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates)
* [Work with dynamic media in [!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic)
* [Content Advisor to access AEM content in Adobe and non-Adobe applications](/help/assets/integrate-adobe-non-adobe-applications.md)
* [Dynamic Media best practices](/help/assets/dynamic-media/dm-best-practices.md)

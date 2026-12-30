---
title: Dynamic Media Integration with Adobe Journey Optimizer
description: Learn how Dynamic Media in AEM Assets integrates with Adobe Journey Optimizer to deliver governed content, 1:1 personalization with Dynamic Media templates, and AI-assisted productivity with Adobe Coworker.
feature: Dynamic Media, Collaboration
role: User
hide: true
index: false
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

[!DNL Dynamic Media] renders each image from a URL on request, which keeps the content connected to [!DNL AEM Assets]. Changes made to an asset in AEM are reflected in AJO content without manual updates, personalized values are applied when a message is sent, and a countdown timer shows the time remaining whenever the customer opens the message.

![Dynamic Media integration with Adobe Journey Optimizer banner image](assets/dynamic-media-ajo-banner.png)

## How [!DNL Dynamic Media] and [!DNL Adobe Journey Optimizer] work together {#how-it-works}

The integration connects content creation in [!DNL AEM Assets] with journey orchestration in AJO:

* **[!DNL AEM Assets] manages and renders the content.** Design teams store, approve, and publish images and [!DNL Dynamic Media] templates in [!DNL AEM Assets]. [!DNL Dynamic Media] generates each rendition on the fly from the asset or template URL.
* **AJO selects and personalizes the content.** Marketers browse approved [!DNL Dynamic Media] assets and templates from within the AJO Email Designer and map template parameters to personalization data.
* **[!DNL Dynamic Media] delivers the result.** When a message is sent or opened, [!DNL Dynamic Media] renders the image with the values passed in the URL, so every recipient sees a version tailored to them while the brand design stays consistent.

The integration delivers value in three areas:

* [**Governance**](#governance): Marketers use only approved, on-brand assets from [!DNL AEM Assets], without leaving AJO.
* [**Personalization**](#personalization): [!DNL Dynamic Media] templates turn one design into 1:1 personalized content for every recipient.
* [**Productivity**](#productivity): [!DNL Adobe Coworker] automates the work of building and activating content variations at scale.

## Keep every campaign on brand with approved assets {#governance}

[Content Advisor](/help/assets/integrate-adobe-non-adobe-applications.md) brings [!DNL AEM Assets] content directly into AJO. When marketers browse for an image or template in the AJO Email Designer, Content Advisor opens within AJO, so they discover and use approved, brand-compliant content without switching to AEM.

In AJO, Content Advisor supports the following [capabilities](/help/assets/integrate-adobe-non-adobe-applications.md#content-advisor-feature-support-adobe-applications):

* [**Campaign briefs to discover relevant assets**](/help/assets/integrate-adobe-non-adobe-applications.md#campaign-briefs-content-advisor): Marketers upload a campaign brief, and Content Advisor analyzes its intent to recommend relevant assets from [!DNL AEM Assets], without manually entering search keywords.
* [**[!DNL Dynamic Media] renditions**](/help/assets/integrate-adobe-non-adobe-applications.md#dynamic-media-renditions-content-advisor): Marketers select ready-to-use, channel-optimized renditions, such as image presets and Smart Crops, and apply [!DNL Dynamic Media] modifiers to preview adjustments in real time. The selected rendition is added to the message without editing or duplicating the original asset.

  ![Content Advisor with the option to search using a campaign brief and smart suggestions of approved assets](assets/dm-ajo-content-advisor-briefs.png)

Marketers also use [AI Search](/help/assets/integrate-adobe-non-adobe-applications.md#content-advisor-ai-search) to describe what they need in natural language, such as "coffee in the mountains," and review [asset metadata](/help/assets/integrate-adobe-non-adobe-applications.md#asset-metadata-content-advisor) consistent with the Assets view, so they choose the correct and approved asset for their content.

Governance continues after a campaign is sent. Every message references an asset through its single [!DNL Dynamic Media] URL instead of storing its own copy. If an image must be withdrawn, for example, because of an error, a rights issue, or an unforeseen event, the team unpublishes or replaces that one asset in [!DNL AEM Assets]. Teams do not need to locate and remove thousands of individual copies across campaigns.

Governance also extends to [!DNL Dynamic Media] templates. When a marketer adds a published template to an email, all of its published parameters are available in the AJO editor. Marketers can update a value, such as the end date of a countdown timer, and preview the change immediately, without going back to [!DNL Dynamic Media].

## Turn one template into a personalized experience for every customer {#personalization}

Use [[!DNL Dynamic Media] templates](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates), a WYSIWYG template editor, to create real-time customizable templates for your banners and flyers. Add parameters to the image, text, shape, and countdown timer layers of a template, then publish it and use [!DNL Dynamic Media] URLs to reposition and resize each layer and update its content in real time. Templates help you deliver 1:1 personalization, reduce manual effort, keep experiences consistent across channels, and update pricing, discounts, and links without recreating the design.

The following video shows how one template powers a personalized Black Friday travel campaign, from design in AEM to delivery in AJO.

>[!VIDEO](https://video.tv.adobe.com/v/3510473/?learn=on){transcript=true}

The design team builds the template once. They import a layered [!DNL Adobe Photoshop] design into AEM, which extracts the layers and turns the design into a [!DNL Dynamic Media] template, so the banner never has to be rebuilt for a new request. In the [template editor](/help/assets/dynamic-media/manage-dynamic-media-templates.md), the team adds parameters for every element that changes per customer, such as the name, loyalty tier, offer, and product images. The template can also be auto-translated into other languages, such as French and Spanish, in seconds. Publishing the template makes it available to marketers in AJO.

In the AJO Email Designer, marketers add the [!UICONTROL Dynamic Media Template] component, which is in Limited Availability, or an [!UICONTROL HTML] component, and select the published template with Content Advisor. The template parameters load automatically, and each one can draw from a different source. [Content Fragments](/help/assets/content-fragments/content-fragments.md) supply campaign copy such as the tagline and call to action, [!DNL Adobe Experience Platform] profile attributes supply values such as the first name and loyalty tier, decision policies supply offers, and external APIs supply business data such as recommended products and prices.

Before sending, marketers simulate the email for different customer profiles to confirm that each recipient sees the right language, offer, and recommendations, without building separate versions of the email. The same template can also be used beyond email, for example in a mobile push notification.

A single template can deliver the following use cases.

### Promotional offer {#promotional-offer}

Instead of showing the same offer to everyone, brands tailor promotions to each customer's profile or context. A text parameter with string and substring support gives each recipient a unique coupon code.

To run the same campaign across regions, marketers enable conditional content on a template block in AJO. Each variant of the block is shown to the audience that meets its condition. For example, customers whose profile country is the United States receive one coupon code, and customers in Canada receive another, all from a single template.

![Simulated emails in AJO where each customer receives a different offer, coupon code, and language from the same template](assets/dm-ajo-promotional-offer.jpg)

### Product recommendations {#product-recommendations}

Brands showcase the products that are most relevant to each customer, based on preferences and behavior. The product image, name, and price layers of the template are parameterized, so every recipient can see a different set of products in the same design.

When recommendations come from a platform outside the Adobe ecosystem, AJO connects to it through integrations. A technical user configures the integration once with the API endpoint, headers, and query parameters. Marketers then select the integration in the personalization editor and map fields from its response, such as the product name, price, and image, to the template parameters. Simulating content variations calls the API at preview time, so marketers review the actual recommendations for each profile before sending. A default image set on the template keeps the email intact if the API does not return an image.

![AJO Edit HTML dialog listing integration fields, such as destination, currency, and price, that are mapped to the customizable URL parameters of a Dynamic Media template](assets/dm-ajo-product-recommendations.jpg)

### Cart abandonment {#cart-abandonment}

When a customer leaves the purchase funnel, brands send personalized reminders that feature the exact products left in the cart, to re-engage the customer and recover potentially lost revenue. The same parameterized product layers that power recommendations display the abandoned items. To add urgency, the reminder can include a GIF-based countdown timer that shows the remaining seconds of a time-bound offer.

### Countdown timer and open-time personalization {#countdown-timer}

A countdown timer layer creates a sense of scarcity, such as the hours left in a Black Friday sale. The design team styles the timer to match the design and sets its end time in the template editor.

Most parameters are applied when the message is sent. The countdown timer is different: [!DNL Dynamic Media] renders it each time the customer opens the message, so it always shows the actual time remaining. Refreshing live data such as prices, availability, and recommendations at open time is coming soon. When open-time personalization becomes available, a customer who opens the email days later sees the latest values without the campaign being resent.

## Scale content production from brief to send with [!DNL Adobe Coworker] {#productivity}

[!DNL Adobe Coworker] adds AI-assisted automation to this workflow. The design team builds a [reusable template](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates#dynamic-media-templates-ajo-coworker) once, and [!DNL Adobe Coworker] builds every variation from it across products, languages, and offers, taking a campaign from a brief to personalized, ready-to-send experiences. The following video demonstrates the workflow.

>[!VIDEO](https://video.tv.adobe.com/v/3510357/?learn=on){transcript=true}

### Generate content variations from one template {#generate-variations}

The workflow starts with a [!DNL Photoshop] file and a CSV file that defines the content variations, such as languages, discounts, coupon codes, and product images. From a single prompt that specifies where to create the content in AEM, [!DNL Adobe Coworker] maps the template layers to the CSV inputs, parameterizes them, and generates the variants, such as French and Spanish versions, in parallel along with their preview links. The repetitive work of building each variation manually disappears.

### Personalize campaigns at scale in AJO {#personalize-at-scale}

With the templates in place, a simple campaign brief in [!DNL Adobe Coworker] starts a personalized AJO campaign, such as a Black Friday email. [!DNL Adobe Coworker] maps the template parameters to the profile attributes of the target audience to personalize elements such as the greeting and product imagery, while API-driven data supplies pricing and availability. Before sending, it previews the email for different customers, so marketers can confirm that each recipient receives content tailored to them.

### Deliver open-time personalization {#deliver-open-time}

Each customer receives an email with a personalized greeting, relevant product imagery, and an exclusive offer. With open-time personalization of live data (coming soon), the same email reflects the latest values whenever it is opened. For example, the promotional price can change between opens while the brand experience stays consistent.

![The same personalized email shown when sent and when opened later, where the product image, offer, and offer expiry update in real time at open](assets/dm-ajo-open-time-sent-vs-opened.jpg)

### Learn from content-level insights {#content-insights}

After delivery, [!DNL Adobe Coworker] goes beyond traditional email analytics to surface insights at the level of individual content, showing what actually drives engagement. These insights feed into future personalization rules, so each campaign improves on the last.

![Content insights chart comparing clicks for two personalized offers, where new customers clicked the 30% off offer twice as often as the 20% off offer](assets/dm-ajo-content-insights.png)

>[!NOTE]
>
>To participate in the [!DNL Dynamic Media] templates with AJO in [!DNL Adobe Coworker] co-innovation program, send an email to `dm-beta-feedback@adobe.com`.

## Availability and considerations {#availability-and-considerations}

Keep the following in mind when planning to use [!DNL Dynamic Media] with AJO:

* The integration is available to customers who use [!DNL Dynamic Media] with [!DNL AEM Assets] as a Cloud Service. [Dynamic Media with OpenAPI capabilities](/help/assets/dynamic-media-open-apis-overview.md) must be enabled.
* [!DNL Dynamic Media] templates and text overlay personalization in AJO are available exclusively in [!DNL Dynamic Media] Scene7 mode.
* Creating a [!DNL Dynamic Media] template by importing an [!DNL Adobe Photoshop] file is in beta.

## See also {#see-also}

* [Manage [!DNL Dynamic Media] templates](/help/assets/dynamic-media/manage-dynamic-media-templates.md)
* [Dynamic Media templates tutorial](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates)
* [Work with dynamic media in [!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic)
* [Content Advisor to access AEM content in Adobe and non-Adobe applications](/help/assets/integrate-adobe-non-adobe-applications.md)
* [Dynamic Media best practices](/help/assets/dynamic-media/dm-best-practices.md)

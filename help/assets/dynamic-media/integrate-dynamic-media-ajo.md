---
title: Dynamic Media Integration with Adobe Journey Optimizer
description: Learn how Dynamic Media in AEM Assets integrates with Adobe Journey Optimizer to deliver governed content, 1:1 personalization with Dynamic Media templates, and AI-assisted productivity with Adobe Coworker.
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

[!DNL Dynamic Media] renders each image from a URL on request, which keeps the content connected to [!DNL AEM Assets]. Changes made to an asset in AEM are reflected in AJO content without manual updates, personalized values are applied when a message is sent, and a countdown timer shows the time remaining whenever the customer opens the message.

![Dynamic Media integration with Adobe Journey Optimizer banner image](assets/dynamic-media-ajo-banner.png)

## How [!DNL Dynamic Media] and [!DNL Adobe Journey Optimizer] work together {#how-it-works}

The integration connects content creation in [!DNL AEM Assets] with journey orchestration in AJO:

* **[!DNL AEM Assets] manages and renders the content.** Design teams store, approve, and publish images and [!DNL Dynamic Media] templates in [!DNL AEM Assets]. [!DNL Dynamic Media] generates each rendition on the fly from the asset or template URL.
* **AJO selects and personalizes the content.** Marketers browse approved [!DNL Dynamic Media] assets and templates from within the AJO Email Designer and map template parameters to personalization data.
* **[!DNL Dynamic Media] delivers the result.** When a message is sent or opened, [!DNL Dynamic Media] renders the image with the values passed in the URL, so every recipient sees a version tailored to them while the brand design stays consistent.

The integration delivers value in three areas:

* **[Governance](#governance)**: Marketers use only approved, on-brand assets from [!DNL AEM Assets], without leaving AJO.
* **[Personalization](#personalization)**: [!DNL Dynamic Media] templates turn one design into 1:1 personalized content for every recipient.
* **[Productivity](#productivity)**: [!DNL Adobe Coworker] automates the work of building, reviewing, and activating content variations at scale.

## Keep every campaign on brand with approved assets {#governance}

[Content Advisor](/help/assets/integrate-adobe-non-adobe-applications.md) is the unified asset selector for accessing [!DNL AEM Assets] content from within AJO. When marketers browse for an image or template in the AJO Email Designer, Content Advisor opens directly in AJO, so they work with approved assets without switching to AEM.

Content Advisor helps marketers find and use the right content in the following ways:

* **Suggestions from a campaign brief**: Marketers upload a campaign brief, and Content Advisor suggests the [!DNL AEM Assets] content that matches it.
* **Semantic search**: Marketers describe what they need in natural language, such as "coffee in the mountains," and Content Advisor returns relevant assets from [!DNL AEM Assets].
* **Asset details**: The details panel shows the metadata of each asset, such as its width, height, and approval status, so marketers can confirm that an asset is ready to use.
* **[!DNL Dynamic Media] renditions**: Marketers choose a preconfigured rendition, such as a Smart Crop, or apply [!DNL Dynamic Media] image modifiers, such as brightness, rotation, or grayscale. The selected rendition is added to the message without any changes to the original asset in AEM.

Governance also extends to [!DNL Dynamic Media] templates. When a marketer adds a published template to an email, all of its published parameters are available in the AJO editor. Marketers can update a value, such as the end date of a countdown timer, and preview the change immediately, without going back to [!DNL Dynamic Media].

## Turn one template into a personalized experience for every customer {#personalization}

Use [[!DNL Dynamic Media] templates](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates), a WYSIWYG template editor, to create real-time customizable templates for your banners and flyers. Add parameters to the image, text, shape, and countdown timer layers of a template, then publish it and use [!DNL Dynamic Media] URLs to reposition and resize each layer and update its content in real time. Templates help you deliver 1:1 personalization, reduce manual effort, keep experiences consistent across channels, and update pricing, discounts, and links without recreating the design.

When you activate a published template natively in AJO, a single design becomes many personalized outputs. The following video demonstrates the end-to-end workflow for a Black Friday travel campaign in four stages.

>[!VIDEO](https://video.tv.adobe.com/v/3510473/?learn=on){transcript=true}

**Create a reusable template in AEM**: The workflow starts in AEM, where the design team imports a layered [!DNL Adobe Photoshop] design. AEM automatically extracts the layers and turns the design into a reusable [!DNL Dynamic Media] template, so the team does not have to rebuild the banner for every request. In the [template editor](/help/assets/dynamic-media/manage-dynamic-media-templates.md), the team adds a countdown timer that matches the design and creates parameters for the elements that change per customer, such as the name, loyalty tier, coupon code, discount, and background image.

The same template can be auto-translated into other languages, such as French and Spanish, in seconds, without recreating the design. After a quick preview, the team publishes the template, which makes it available to marketers in AJO.

**Personalize the template in AJO**: In the AJO Email Designer, marketers drag an [!UICONTROL HTML] component onto the email and use Content Advisor to select the published [!DNL Dynamic Media] template from the [!DNL AEM Assets] repository. When the template is selected, its parameters load automatically, ready to be connected to the data that drives personalization.

Each parameter can draw from a different source, so one template combines campaign content, customer data, and offers. [Content Fragments](/help/assets/content-fragments/content-fragments.md) from AEM supply campaign copy such as the tagline and call to action, [!DNL Adobe Experience Platform] profile attributes supply values such as the first name and loyalty tier, and decision policies supply personalized coupon codes and discounts. External APIs can also feed business data, such as recommended destinations, prices, and available seats, into the template.

**Simulate and review the personalized email**: Before sending, marketers simulate the email for different customer profiles to confirm that each recipient receives the right content. This lets teams check language, offers, and recommendations for each audience without building separate versions of the email.

In the video, the same template renders in Spanish and French for different profiles, each with its own destination recommendations, coupon code, and discount.

**Deliver and keep content current at open time**: After the campaign is sent, values such as the customer's name and assigned offer are applied at send time. The countdown timer is rendered each time the message is opened, so it always reflects the time remaining. Refreshing live data such as prices, availability, and recommendations at open time is coming soon. With it, a customer who opens the email days later sees the latest values without the campaign being resent.

The same templates also work beyond email. For example, an animated countdown timer template can be used in a mobile push notification. Teams spend less time on repetitive production, launch campaigns faster, and deliver consistent, personalized experiences across email, web, and mobile.

### Promotional offer {#promotional-offer}

Instead of showing the same offer to everyone, brands tailor promotions to each customer's profile or context. In the template, the coupon code is a text parameter, and string and substring values let each recipient receive a unique code.

In AJO, marketers can run the same campaign across regions with conditional content. Enabling conditional content on a template block creates variants of that block, each shown to the audience that meets its condition. For example, customers whose profile country is the United States receive one coupon code, and customers in Canada receive another, all from a single template.

### Product recommendations {#product-recommendations}

Brands showcase the products that are most relevant to each customer, based on preferences and behavior. In the template, the product image, name, and price layers are parameterized, so every recipient can see a different set of products in the same design.

When recommendations come from a platform outside the Adobe ecosystem, AJO connects to it through integrations. A technical user configures the integration once in AJO, with the API endpoint, headers, and query parameters. Marketers then select the integration in the personalization editor and map fields from its response, such as the product name, price, and image, to the template parameters. Simulating content variations calls the API at preview time, so marketers can review the actual recommendations for each profile before sending.

A default image can be set for each [!DNL Dynamic Media] template, so the email still renders correctly if the API call does not return an image.

### Cart abandonment {#cart-abandonment}

When a customer leaves the purchase funnel, brands send personalized reminders that feature the exact products left in the cart, to re-engage the customer and recover potentially lost revenue. The same parameterized product layers that power recommendations can display the abandoned items.

To add urgency, a cart abandonment message can include a GIF-based countdown timer that shows the remaining seconds of a time-bound offer.

### Countdown timer {#countdown-timer}

The countdown timer is a template layer that creates a sense of scarcity, such as the hours left in a Black Friday sale. The design team styles the timer to match the design and sets its end time in the template editor, and marketers can change the end time in AJO.

The countdown timer is open-time personalization. [!DNL Dynamic Media] renders the timer when the customer opens the message, so it shows the actual time remaining rather than the time at send. All other personalization in a template, including values from APIs, is currently applied at send time.

## Scale content production from brief to send with [!DNL Adobe Coworker] {#productivity}

[!DNL Adobe Coworker] adds AI-assisted automation to this workflow. The design team builds a [reusable template](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates#dynamic-media-templates-ajo-coworker) once, and [!DNL Adobe Coworker] builds every variation from it across products, languages, and offers, taking a campaign from a brief to personalized, ready-to-send experiences. The following video demonstrates the workflow.

>[!VIDEO](https://video.tv.adobe.com/v/3510357/?learn=on){transcript=true}

**Generate content variations from one template**: The workflow starts with a [!DNL Photoshop] template and a CSV file that defines the content variations, such as languages, discounts, coupon codes, and product images. A single prompt to [!DNL Adobe Coworker] specifies where to create the content in AEM and which review tasks to set up.

[!DNL Adobe Coworker] maps the template layers to the CSV inputs, parameterizes them, and generates the variants, such as French and Spanish versions, in parallel along with their preview links. This removes the repetitive work of building each variation by hand, and the team previews and publishes each variant before it is used in a campaign.

**Personalize campaigns at scale in AJO**: With approved templates in place, a simple campaign brief in [!DNL Adobe Coworker] starts a personalized AJO campaign, such as a Black Friday email. [!DNL Adobe Coworker] maps the template parameters to the target audience's profile attributes to personalize elements such as the greeting and product imagery, while API-driven data supplies real-time pricing and availability.

Before sending, [!DNL Adobe Coworker] previews the same email for different customers, so marketers can confirm that each recipient receives content tailored to them.

**Deliver open-time personalization**: Each customer receives an email with a personalized greeting, relevant product imagery, and an exclusive offer. Open-time personalization of live data from [!DNL Dynamic Media] templates is coming soon. With it, the same email reflects live customer data whenever it is opened.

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
* Creating a [!DNL Dynamic Media] template by importing an [!DNL Adobe Photoshop] file and the GIF-based countdown timer are in beta.
* The countdown timer is the only open-time personalization available today. Values from integrations and other parameters are applied at send time. Open-time refresh of live data, such as prices and inventory, is coming soon.
* Customers with subscriptions to the Enhanced Security SKU cannot use any [!DNL Dynamic Media] capabilities, including [!DNL Dynamic Media] templates, on that Cloud Services program.
* For healthcare customers, the integration requires additional add-on offerings.

## See also {#see-also}

* [Manage [!DNL Dynamic Media] templates](/help/assets/dynamic-media/manage-dynamic-media-templates.md)
* [Dynamic Media templates tutorial](https://experienceleague.adobe.com/en/docs/experience-manager-learn/assets/dynamic-media/images/dynamic-media-templates)
* [Work with dynamic media in [!DNL Adobe Journey Optimizer]](https://experienceleague.adobe.com/en/docs/journey-optimizer/using/content-management/combine/aem-dynamic)
* [Content Advisor to access AEM content in Adobe and non-Adobe applications](/help/assets/integrate-adobe-non-adobe-applications.md)
* [Dynamic Media best practices](/help/assets/dynamic-media/dm-best-practices.md)

---
title: Headless Content Delivery using Content Fragments with GraphQL (Assets - Content Fragments)
description: Learn the basic concepts of realizing an AEM Headless CMS using Content Fragments with GraphQL for headless content delivery.
feature: Content Fragments
badgeSaas: label="AEM Assets" type="Positive" tooltip="Applies to AEM Assets)."
exl-id: 4a3b030d-ed59-4920-bf94-e00a45f85b51
role: User
solution: Experience Manager Sites
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
feature_v2:
  - id: a642c50e-80eb-4fc1-a5d2-f3762d1f841d
    internal-label: Administration
subfeature_v2:
  - id: e9db7c79-8f65-4281-a439-c9049296d903
    internal-label: Content Fragments
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---
# Headless Content Delivery using Content Fragments with GraphQL {#headless-content-delivery-using-content-fragments-with-graphQL}

With Content Fragments and the GraphQL API you can use Adobe Experience Manager (AEM) as a Cloud Service as a Headless Content Management System (CMS). 

This is achieved using Content Fragments, together with the AEM GraphQL API (a customized implementation, based on standard GraphQL), to headlessly deliver structured content for use in your applications. The ability to customize a single API query lets you retrieve and deliver the specific content that you want/need to render (as the response to the single API query).

>[!NOTE]
>
>See also:
>
>* [What is Headless?](/help/headless/what-is-headless.md) for an introduction to Headless concepts and terminology.
>
>* [Headless and AEM](/help/headless/introduction.md) for an introduction to Headless Development for AEM Sites as a Cloud Service.

>[!NOTE]
>
>GraphQL is currently used in two (separate) scenarios in Adobe Experience Manager (AEM) as a Cloud Service:
>
>* [AEM Commerce consumes data from a commerce platform via GraphQL.](/help/commerce-cloud/cif-storefront/integrating/magento.md)
>* [AEM Content Fragments work together with the AEM GraphQL API (a customized implementation, based on standard GraphQL), to deliver structured content for use in your applications](/help/headless/graphql-api/content-fragments.md).

## Headless CMS {#headless-cms}

A Headless Content Management System (CMS) is a back-end only content management system, designed and built explicitly as a content repository that makes content accessible via an API, for display on any device.

In terms of authoring Content Fragments in AEM this means that:

* You can use Content Fragments to author content that is not primarily intended to be directly published (1:1) on formatted pages.

* The content of your Content Fragments is structured in a predetermined manner - according to the Content Fragment Models. This simplifies access for your applications, which will further process your content. 

## GraphQL - An Overview {#graphql-overview}

GraphQL is:

* "*...a query language for APIs and a runtime for fulfilling those queries with your existing data.*". 

  See [GraphQL.org](https://graphql.org)

The [AEM GraphQL API](#aem-graphql-api) lets you perform (complex) queries on your [Content Fragments](/help/assets/content-fragments/content-fragments.md); with each query being according to a specific model type. The content returned can then be used by your applications. 

## AEM GraphQL API {#aem-graphql-api}

For Adobe Experience as a Cloud Experience, a customized implementation of the standard GraphQL API has been developed. See [AEM GraphQL API for use with Content Fragments](/help/headless/graphql-api/content-fragments.md) for details. 

The AEM GraphQL API implementation is based on the [GraphQL Java libraries](https://graphql.org/code/#java).

## Content Fragments for use with the AEM GraphQL API {#content-fragments-use-with-aem-graphql-api}

[Content Fragments](#content-fragments) can be used as a basis for GraphQL for AEM queries as:

* They enable you to design, create, curate and publish page-independent content.
* The [Content Fragment Models](#content-fragments-models) provide the required structure by means of defined data types.
* Certain data types can be used in your model to introduce additional levels of structure with [Nested content](#nested-content).

![Content Fragments for use with GraphQL](assets/cfm-nested-01.png "Content Fragments for use with GraphQL")

### Content Fragments {#content-fragments}

Content Fragments:

* Contain structured content.

* They are based on a [Content Fragment Model](#content-fragments-models), which predefines the structure for the resulting fragment.
  
### Content Fragment Models {#content-fragments-models}

These [Content Fragment Models](/help/assets/content-fragments/content-fragments-models.md):

* Are used to generate the [Schemas](https://graphql.org/learn/schema/), once **Enabled**.

* Provide the data types and fields required for GraphQL. They ensure that your application only requests what is possible, and receives what is expected.

* Certain data types can be used in your model to introduce additional levels of structure with [Nested content](#nested-content).

### Nested Content {#nested-content}

Nested content introduces additional levels of structure through the use of certain data types in your Content Fragment Model. 

Nested content is of particular interest in conjunction with GraphQL. Data types that can realize nested content are:

* **[Fragment Reference](/help/assets/content-fragments/content-fragments-models.md#fragment-reference)**:

  * References another fragment, dependent on a specific Content Fragment Model.

  * Lets you retrieve structured data.

    * When defined as a **multifield**, multiple sub-fragments can be referenced (retrieved) by the prime fragment.

* **[Composite](/help/assets/content-fragments/content-fragments-models.md#composite-data)** 

  * The Composite data type enables Content Fragments to store hierarchical, structured data by allowing fields to contain nested sub-fields. 
  
    * The sub-fields (children) are themselves structured content, defined by user-specified Content Fragment Models and fully embedded in the parent fragment.

* **[Content Reference](/help/assets/content-fragments/content-fragments-models.md#content-reference)**

  * Provides a simple reference to other content; of any type.

### JSON Preview {#json-preview}

To help with designing and developing your Content Fragment Models, you can preview [JSON output](/help/assets/content-fragments/content-fragments-json-preview.md).

## Learning to use GraphQL with AEM - Sample Content and Queries {#learn-graphql-with-aem-sample-content-queries}

See [Learning to use GraphQL with AEM - Sample Content and Queries](/help/headless/graphql-api/sample-queries.md) for an introduction to using the AEM GraphQL API.

## Tutorial - Getting Started with AEM Headless and GraphQL

Looking for a hands-on tutorial? Check out [Getting Started with AEM Headless and GraphQL](https://experienceleague.adobe.com/docs/experience-manager-learn/getting-started-with-aem-headless/graphql/overview.html) end-to-end tutorial illustrating how to build-out and expose content using AEM's GraphQL APIs and consumed by an external app, in a headless CMS scenario.

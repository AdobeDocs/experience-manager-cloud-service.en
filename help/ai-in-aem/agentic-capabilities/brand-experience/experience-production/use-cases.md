---
title: Experience Production Agentic Capabilities Overview
description: Learn how the Experience Production Agentic Capabilities in AEM help you accelerate your content creation and automatically orchestrate changes.
feature: Edge Delivery Services, Agentic AI
role: User, Admin, Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: f2d27a5f-0d67-4d85-8a24-86a8d8a3574b
    internal-label: Developer tools
  - id: ac5ecfc1-cc78-4ecc-a90a-0362685062ce
    internal-label: AI Tools
subfeature_v2:
  - id: f88183b7-5ea5-436c-ac46-96b53f0281ea
    internal-label: Edge Delivery Services
  - id: f1710108-e0d1-47e5-9952-1888729a03da
    internal-label: Agentic AI
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---

# Experience Production Agentic Capabilities {#experience-production-agentic-capabilities}

The Experience Production Agentic Capability of Adobe Experience Manager (AEM) as a Cloud Service collaborates with [Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/overview) ![CoWorker Chat icon](forms/assets/spectrum-ai-mark.svg){width="20"} to help you accelerate your content creation and automatically orchestrate changes.

A range of use-cases are covered.

## Use cases - Sites {#use-cases-sites}

| Use Case | Description | Skill(s) | Application | Sample Prompts |
| --- | --- | --- | --- | --- |
| Update AEM pages  | Perform actions such as updating, removing, replacing, or adding content elements to keep experiences accurate and current. Inputs can be natural language or visual annotations like PDFs or screenshots. | `aem-sites-pages-update` | Adobe Experience Manager (AEM) | On &lt;URL&gt; update the headline to Hello World<br><br>on &lt;URL&gt; change “Take our Coffee Quiz” button to a more engaging version<br><br>Update &lt;URL&gt; based on the attached<br><br>on &lt;URL&gt; I want to a add a new teaser section to the bottom of the page about a promotion we are running in the month of august that is buy a coffee machine and get 2 bags of coffee free. Also find image of friends drinking coffee and use that in the teaser |
| Update AEM in bulk | Perform bulk actions across multiple pages at the same time such as removing, replacing, or adding content elements to keep experiences accurate and current. | `aem-sites-pages-bulkreplace` | Adobe Experience Manager (AEM) | on &lt;aem path&gt; update all pages that contain copy "MyBarista\" to "BrewPass" |
| Create a new AEM page | Creates new on-brand pages using natural language. The skill accelerates page production for Adobe Experience Manager (AEM) as a Cloud Service and Edge Delivery Services. | `aem-sites-pages-create` | Adobe Experience Manager (AEM) | Create a new page based on the attached brief using the reference page &lt;aem page&gt; and put it here &lt;destination_URL&gt;. |
| Personalize Page | Creates a new personalized page using audience information from CDP and/or Persona information from Experience Context. | `aem-sites-page-personalize` | Adobe Experience Manager (AEM) | Build a landing page for one of our audiences. |
| Edit Content Fragments | Use natural language to manage a single Content Fragment or hundreds at once. AI handles search, creation, updates, publishing, tagging, and other content operations while automatically enforcing the appropriate governance workflow. | `aem-sites-contentfragments-bulk-edit` | Adobe Experience Manager (AEM) | find Content Fragments under &lt;CF_path&gt; whose calories field is set to 150  and update to 200 also update the 'Serving Style' field on the same fragments to 'Iced'<br><br>Create 3 fragments ones under &lt;CF_path&gt;  name them 'Cortado Freddo Summer’, 'Turkish Coffee Summer’, 'Café de Olla Summer’ and 'Calories' 150 each. Tag the 3 fragments with the 'Frescopa : Coffee' tag |
| Discovery Content Fragments | Find content fragments using natural language. Supports both semantic (intent) based or keyword based search. | `aem-sites-contentfragments-discover` | Adobe Experience Manager (AEM) | find Content Fragments under &lt;CF_path&gt; whose calories field is set to 150  |
| Go from Figma to Visual Content Fragment | Import designs directly from Figma into Adobe Experience Manager using natural language. The skill automatically creates the required content model, content fragment, assets, and visualization template, enabling business users to move from design to web-ready content in minutes without manual setup. | `aem-sites-visualcontentfragments-create` | Adobe Experience Manager (AEM) | Import from &lt;Figma_URL&gt; |
| Inspect Content Fragments for dependencies, semantic readiness, and publish readiness | Optimize and manage Content Fragments for AI-powered experiences through readiness checks that include semantic analysis and impact assessment. Evaluates content quality, metadata, structure, schema compliance, and references to surface issues affecting search, publishing, translation, or headless delivery. Analyzes dependencies across Content Fragments, collections, assets, models, and pages to identify risks and recommend safe actions. Finally it provides assessments with guided, human-reviewed remediation steps. | `aem-sites-contentfragments-inspect` | Adobe Experience Manager (AEM) |Run a health check on the folder &lt;CF_path&gt;<br><br>Is content fragment  &lt;CF_path&gt; ready to publish?<br><br>is folder &lt;CF_path&gt; ready for semantic search?<br><br>Is this Content Fragment &lt;CF_path&gt; being referenced by other fragments? What will happen if I delete it?<br><br>Show me the dependency tree for &lt;CF_path&gt; |

## Use cases - Forms {#use-cases-forms}

For a fuller picture of the Forms capability, including benefits, skills, personas, and limitations, see [Forms Agentic Capabilities Overview](/help/ai-in-aem/agentic-capabilities/brand-experience/experience-production/forms/forms-use-cases.md).

Describe the task in Coworker Chat using natural language.

| Use Case | Description | Application | Sample Prompts |
| --- | --- | --- | --- |
| Create form using natural language intent | Generate a new Adaptive Form from a plain-language description of the fields and purpose | Adobe Experience Manager (AEM) | "Create an employee onboarding adaptive form"<br><br>"Create a &lt;form type&gt; adaptive form" |
| Create form using attached brief | Generate a form from an uploaded requirements brief describing fields and flow | Adobe Experience Manager (AEM) | "Create a form using the attached brief" |
| Create form using attached image/screenshot | Generate a form by interpreting a screenshot or image of a reference form or mockup | Adobe Experience Manager (AEM) | "Create a form as per the attached image" |
| Create form using attached PDF | Generate a form by importing an existing PDF form | Adobe Experience Manager (AEM) | "Create a form from this attached PDF" |
| Import a PDF or XDP | Convert a PDF or XDP from AEM's Digital Assets Management (DAM) repository into an Adaptive Form. Supply the asset path, form name, and destination folder. | Adobe Experience Manager (AEM) | "Convert the PDF at &lt;DAM asset path&gt; into a Core Components Adaptive Form named &lt;form name&gt;"<br><br>"Import the XDP at &lt;DAM asset path&gt; into an Adaptive Form" |
| Update form, add/edit fields | Add, edit, or remove fields on an existing form | Adobe Experience Manager (AEM) | "Add Middle Name field below First Name field"<br><br>"Mark all fields in &lt;panel&gt; as required"<br><br>"Remove the Fax Number field"<br><br>"Rename the Comments field to Additional Notes" |
| Configure field properties | Set field-level properties such as placeholder text, format validation, dropdown options, and file-type/size restrictions | Adobe Experience Manager (AEM) | "Add a text input field for Company Name with placeholder 'Enter your company name'"<br><br>"Configure the Phone Number field with format (XXX) XXX-XXXX and validation"<br><br>"Add a file upload field for Resume with PDF and DOC restrictions, max 5MB"<br><br>"Add a &lt;field type&gt; field for &lt;field name&gt; with placeholder '&lt;placeholder text&gt;'" |
| Add smart/knowledge-based fields | Add dropdown or selection fields pre-populated using the AI's built-in knowledge base, without manually specifying every option, for example, country/state lists, industry codes, currency codes, or job titles | Adobe Experience Manager (AEM) | "Add a dropdown for departure airports with all major international airports"<br><br>"Add a complete list of US states with abbreviations"<br><br>"Add a field for industry classification with NAICS codes" |
| Update form layout | Adjust the layout of an existing form, including field order, column span, and panel structure | Adobe Experience Manager (AEM) | "Put First Name and Last Name fields in a 2 column layout, 50/50"<br><br>"Put &lt;field 1&gt; and &lt;field 2&gt; fields in a &lt;N&gt; column layout" |
| Update form using attached guidelines | Revise an existing form to align with an uploaded guidelines document | Adobe Experience Manager (AEM) | "Update this form to match the attached guidelines document" |
| Add business logic | Describe show/hide conditions, calculations, field dependencies, and validation in plain language. Coworker creates business rules that control the dynamic behavior of Adaptive Forms. It can use existing custom functions created by developers, but does not create custom functions. | Adobe Experience Manager (AEM) | "Show the Company field only when Employee Type is Contractor"<br><br>"Make the Email field required and validate it as an email address"<br><br>"Hide the Shipping Address section when Same as Billing Address is checked"<br><br>"Calculate Total as Quantity multiplied by Unit Price" |
| Edit an existing rule | Change a rule's condition, actions, or called service. Other rules on that field stay unchanged. Coworker cannot delete rules. | Adobe Experience Manager (AEM) | "Change the rule on Company so it is shown when Employee Type is Contractor or Partner"<br><br>"If the Lookup button's service call fails, clear Customer Name" |
| Call services from form rules | Call a configured Form Data Model (FDM) service or REST API integration on a form event. FDM services can use SOAP, OData, or a database. Specify inputs, response mappings, and what happens on success or failure. | Adobe Experience Manager (AEM) | "When Lookup is clicked, call the customer lookup service with Customer ID as input. On success, populate Customer Name from the response. On failure, clear Customer Name and show an error message." |
| Create a REST API integration | Create an integration from API documentation, an OpenAPI or Swagger specification, a cURL command, or a sample response. New integrations run in the browser. The API must work without authentication and allow cross-origin resource sharing (CORS) from the form's host. | Adobe Experience Manager (AEM) | "Create a REST API integration from the attached OpenAPI specification for the &lt;operation&gt; operation" |
| Edit a REST API integration | Change an integration's URL, HTTP method, headers, or input and output mappings. Changes affect all forms that use the shared integration. | Adobe Experience Manager (AEM) | "Add an optional lang query parameter to &lt;integration name&gt; with a default value of en" |
| Configure form submit action | Set up how a form submits to cloud storage (Azure Blob, OneDrive, SharePoint doc library, SharePoint list), CRM/marketing platforms (Marketo), Adobe Experience Platform, generic web protocols (REST via FDM, OData, SOAP, REST endpoint/webhook), email, or a custom submit action bundle. Supported on both Cloud Service and Edge Delivery Services. The connector must already be configured in AEM before Coworker can select and set it. | Adobe Experience Manager (AEM) | "Configure the form to send data to a REST endpoint"<br><br>"Submit to Azure Blob"<br><br>"Submit to SharePoint doc library"<br><br>"Submit to Adobe Experience Platform"<br><br>"Send email on submit"<br><br>"Use my custom submit action"<br><br>"Submit to REST endpoint &lt;url&gt;" |
| Embed form onto a site's page | Place an existing or newly created form onto a designated AEM Sites page (supported on Edge Delivery Services pages only) | Adobe Experience Manager (AEM) | "Embed this form on the homepage of our site"<br><br>"Embed this form on &lt;page path&gt;" |

## Use cases - Interactive Communications {#use-cases-interactive-communications}

Interactive Communication (IC) workflows focus on print documents such as account statements, renewal notices, and service records. For prerequisites, author personas, example screenshots, and limitations, see [Interactive Communications agentic capabilities](/help/ai-in-aem/agentic-capabilities/brand-experience/experience-production/forms/interactive-communication-use-cases.md).

| Use Case | Description | Skill(s) | Application | Sample Prompts |
| --- | --- | --- | --- | --- |
| Create a separate communication | Describe the new IC you want to create in Coworker, using a brief or an enabled template as a starting point. | `aem-forms-interactivecommunication-create` | Adobe Experience Manager (AEM) Forms | Create a separate new Interactive Communication named service-record with the title Service Record. |
| Build from an image or PDF | Create a communication from a supplied source, or open an existing IC and describe the content to reconstruct through Coworker Chat. Review extracted text, layout, and pagination. | `aem-forms-interactivecommunication-create`<br><br>`aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Use the attached image to add only the missing Service details section to the open IC. Preserve all existing content and formatting. |
| Inspect the current communication | Read the open document's structure, fields, bindings, and available lock information before planning changes. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | What sections and fields are in this communication? |
| Add or edit document content | Add supported components or change existing wording and labels, respecting editor protections. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Rename the Equipment name field to Machine name. |
| Create or update a table | Specify columns, header formatting, and the exact number of blank body rows. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Add a Maintenance log below Equipment details with columns Date, Task, Technician, Outcome, and Notes. Use a bold header and exactly six blank body rows. Do not add sample records. |
| Change layout or appearance | Apply supported styles and placement changes. In positioned layouts, inserting a section shifts subsequent sections and creates a page if needed; appending a section can also create a page when space runs out. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Make the Service introduction heading 12 pt, bold, and dark blue (#003366). Change nothing else. |
| Bind fields to existing data | Bind existing components or build content in the open IC from supported nonrepeating scalar fields and simple groups in the attached model. This workflow does not attach or replace the model. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Bind the Technician field in Service details to /serviceRecord/technician in the attached data model. Keep its value blank. |
| Develop content through guided discovery | Discuss section contents, resolve missing choices, and review the complete proposed scope before approving editor changes. | `aem-forms-interactivecommunication-edit` | Adobe Experience Manager (AEM) Forms | Help me plan a service follow-up communication. Suggest useful sections, but do not build anything until I approve the complete draft. |

Live-editor changes remain unsaved until you select **[!UICONTROL Save]** in the IC Editor. These IC skills do not publish communications or apply Adaptive Forms rules and submission settings.


<!--
## Known limitations {#known-limitations}

Based on a team bug bash (~191 scripted scenarios), cross-checked against independent verification. Point-in-time snapshot as of 2026-08-14 — re-verify against ongoing testing before publishing.

Confirmed working:

- All four creation paths: natural-language intent, attached brief, attached screenshot, attached PDF
- Simple layout edits: column span/width, field and panel reordering, multi-column layout within a panel
- Guidelines-file-driven updates (e.g., a markdown guidelines doc)
- Site-page embedding — Edge Delivery Services (EDS) only
- Simple field-level rules (show/hide) on non-fragment fields
- REST and email submit to a known endpoint

Confirmed broken / not yet supported:

1. Structural layout conversion (flat form to wizard/accordion/tabs) is additive-only — it adds a new, empty structure alongside existing content instead of migrating it. Even a wizard built from scratch has no real multi-step or collapse behavior.
2. Site-page embedding on Core Components pages is not supported (EDS only).
3. Form Fragment blindness — fields living inside a referenced Form Fragment are invisible to rename, rules, colspan/styling, and field-count introspection. Largest cluster of bugs in the bash. High risk for any form built on reusable fragments/panels.
4. No post-creation branding/theme workflow — theme is only selectable at creation time; no way to change brand color, font, or add a logo afterward.
5. Repeatable fields/panels — backend properties (min/max, repeatable flag) can be set correctly, but the "add another instance" gesture is unreliable in the previewer.
6. Minor: checkbox creation intermittently fails (missing checked/unchecked values).
-->

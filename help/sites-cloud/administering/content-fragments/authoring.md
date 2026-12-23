---
title: Authoring Content Fragments
description: Understand how to author content for your Content Fragments, and create variations of that content according to purpose. Content Fragments provide added flexibility for both headless delivery and page authoring.
feature: Content Fragments
role: User, Developer
badgeSaas: label="AEM Sites" type="Positive" tooltip="Applies to AEM Sites)."
exl-id: a2f2b617-3bdf-4a22-ab64-95f2c65adc82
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Authoring Content Fragments {#authoring-content-fragments}

Authoring your Content Fragments is focused on both headless delivery and page authoring.

There are two editors available for Content Fragments. The editor described in this section:

* has been developed for headless content delivery (though it can be used for all scenarios)
* is available from the **Content Fragments** console

This editor provides:

* [Auto-saving](#saving-autosaving), to prevent accidental loss of edits.
* [Undo and redo](#undo-redo-changes) for field changes.
* [Use of the Content Advisor to upload assets as content references](#reference-images), without having to upload them to the Asset DAM first.
* [Preview](#preview-content-fragment) of the rendered experience delivered by the Content Fragment.
* Ability to [Publish](#publish-content-fragment) and [Unpublish](#unpublish-content-fragment) from the editor.
* Ability to [view, and open, associated language copies](#view-language-copies) in the editor.
* Ability to manage the [Version history](#version-history). In the editor you can view version details, create a new version, compare versions, and revert to a selected version.
* Ability to [view, and open, parent references](#view-parent-references).
* Ability to view details of ongoing and completed [workflows](#view-workflows) that have been applied to the fragment.
* Ability to [show, and edit, the properties, metadata and tags](#view-and-edit-properties-metadata-and-tags),
* A hierarchical view of the Content Fragment, and its references, using the [Structure tree](#structure-tree).
* Ability to [cancel, and revert to, inheritance](#cancel-and-revert-to-inheritance), when the fragment is part of a [Live Copy](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md)

>[!NOTE]
>
>Be aware of the [Best Practices](/help/sites-cloud/administering/content-fragments/overview.md#best-practices) when working with your Content Fragment Models and Content Fragments.

>[!WARNING]
>
>The editor described in this section is *only* available in the [Unified Shell](/help/overview/aem-cloud-service-on-unified-shell.md); so *online* Adobe Experience Manager (AEM) as a Cloud Service, not a local instance.

## Content Fragment Editor {#content-fragment-editor}

When you first open the Content Fragment Editor, you see four main areas:

* top toolbar: for key information, and actions
  * a link to the Content Fragment Console (Home icon)
  * information about the model, and folder
  * links to [Preview](#preview-content-fragment); if the Default Preview URL Pattern is configured for the model
  * [Publish](#publish-content-fragment), and [Unpublish](#unpublish-content-fragment) actions
  * an option to show all **Parent References** (link icon)
  * an option to show details of the ongoing and completed [workflows](#view-workflows) that have been applied to the fragment
  * the fragment **[Status](/help/sites-cloud/administering/content-fragments/managing.md#statuses-content-fragments)**, and last saved information
  * **[Undo and Redo](#undo-redo-changes)** buttons next to the save indicator
  * a toggle to switch to the original (/help/sites-cloud/administering/content-fragments/assets-based) editor

    >[!WARNING]
    >
    >The original editor opens in the same tab. It is not recommended to have both editors open at the same time.

  * Any warnings that are valid for the fragment and your account. For example, if you do not have the correct privileges to edit the fragment, or if another user has [checked out](/help/sites-cloud/administering/content-fragments/managing.md#check-out-and-check-in) the fragments you will only have read access.

* left panel: shows the **[Variations](#variations)** for the Content Fragment, and its **Fields**:
  * these links can be used to [navigate the Content Fragment structure](#navigate-structure)
* right panel: presents tabs [showing the properties, metadata and tags](#view-and-edit-properties-metadata-and-tags), information about the [version history](#version-history), and information related to any [language copies](#view-language-copies)
  * in the **Properties** tab you can update the **Title** and **Description** properties of the fragment, or **Variation**
  * In the **Comments** tab you can add, and read, comments to help you collaborate with other authors
* central panel: shows the actual fields, and content, of the selected variation
  * allows you to edit the content
    * when configured (as multiple) in the model, various data types allow you to **Add** instances of the relevant field
  * if **Tab Placeholder** fields are defined within the model they are shown here and:
    * can be used for navigating
    * will either be shown horizontally, or as a drop-down list
  * if a [UI schema](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#ui-schema) is configured for the model, it defines the layout of the fields, including tabs, group headings, and collapsible groups
    * select a collapsible group's heading to expand or collapse its fields
    * fields can be shown, hidden, enabled, or disabled according to conditions based on field values

  >[!NOTE]
  >
  >Depending on definitions in the underlying model, fields can be subject to certain types of [Validation](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#validation).
  >
  >A configured UI schema can also apply conditional validation. For example, changing a media type can change which reference field is required.

![Content Fragment Editor - Overview](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-overview.png)

## Navigate the Content Fragment structure {#navigate-structure}

A single Content Fragment;

* Consists of two levels:

  * **[Variations](#variations)** of the Content Fragment
  * **Fields** - defined by the Content Fragment Model, and used by every variation

* Can contain a variety of references.

### Variations and Fields {#variations-and-fields}

In the left panel you can see:

* the list of **[Variations](#variations)** that have been created for this fragment:
  * **Main** is the Variation that is present when the Content Fragment is first created, you can add others later
  * you can also [create a Variation](#create-variation)
* the **Fields** within the fragment, and its variations:
  * the icon indicates the [Data Type](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#data-types)
  * the text is the field name
  * together these provide a direct link to the field content in the central panel (for the current Variation)

When a [UI schema](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#ui-schema) is configured, use its tabs and group headings to navigate the fields in the central panel. Collapsible groups can initially be expanded or collapsed, depending on the configuration.

### Follow Links {#follow-links}

In various parts of the editor you can see the link icon. This icon can be used to open the item shown; for example, a Content Fragment Model, a Parent Reference, or a fragment that is referenced:

![Content Fragment Editor - Link Icon](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-link-icon.png)

### Structure tree {#structure-tree}

Open the **Structure tree** tab from the editor toolbar to show the hierarchical structure of the Content Fragment, and its references. Use the link icons to navigate to the references.

![Content Fragment Editor - Structure tree](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-structure-tree.png)

>[!NOTE]
>
>See [Analyzing Content Fragment Structure - Structure tree](/help/sites-cloud/administering/content-fragments/analysis.md#structure-tree) for more details.

### JSON preview {#json-preview}

When developing the models for Content Fragments as part of your AEM headless implementation, you might want to view sample JSON output for a content fragment, as based on a model. For example, to get an idea of how the final output will look. This could be helpful when validating the model JSON structure, maybe with default sample content per data type.

To view, open the **JSON preview** tab:

![Content Fragment Editor - JSON preview](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-json-preview.png)

## Saving and auto-saving {#saving-autosaving}

With every update that you make, the Content Fragment is automatically saved. The last time saved is shown in the top toolbar.

## Undo and redo changes {#undo-redo-changes}

Use **Undo** to reverse changes in the Content Fragment Editor. Use **Redo** to reapply changes you have undone. Changes made with these actions are [automatically saved](#saving-autosaving).

Select **Undo** or **Redo** from the top toolbar. The actions are disabled when no change is available for that action. 

![Content Fragment Editor - Undo and Redo](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-undo-redo.png)

You can also use [keyboard shortcuts](/help/sites-cloud/administering/content-fragments/keyboard-shortcuts.md#content-fragment-editor-keyboard-shortcuts).

Be aware that:

* The editor records changes per field, rather than individual keystrokes. 

  * For on-blurable fields such as text, number, JSON fields (fields that you can de-focus), using the keyboard shortcuts will use the default browser behavior, and only once the field loses focus will the change be recorded in the editor changes history.
  
  * For the non-on-blurable fields such as references, tags, enumeration, boolean fields, the changes are recorded automatically in the editor changes history.

  * Both the header buttons and keyboard shortcuts with no canvas field focused, will automatically pick the changes from the editor history stack, not the browser history.

  * For example, if there are changes in the history and the user edits a text field, undoing a few times will undo the current changes using the browser default history (that are not already available in the editor history stack). Once this is empty, it will undo the changes from the history stack.

  * The changes are recorded per canvas, not per field, and the order of applying them depends on the order they were done; the history stack is preserved for the current variation (main/non-main variation), and it gets refreshed on navigation.

  * The user can select the header buttons or press the keyboard shortcuts multiple times. All the changes will be applied until this stops, and focus will be navigated to the last field that had the changes applied.

* Undo and redo apply to field changes. They do not reverse actions such as uploading an asset, creating a variation, or publishing a fragment. 

* Navigation that changes the focus, such as switching variations, viewing versions, or opening a referenced fragment, resets the undo and redo history.

## Variations {#variations}

[Variations](/help/sites-cloud/administering/content-fragments/overview.md#main-and-variations) are a significant feature of AEM's Content Fragments. They allow you to create and edit copies of the **Main** content for use on specific channels, and scenarios, making headless content delivery and page authoring even more flexible.

From the editor you can:

* [Create variations](#create-variation) of the **Main** content

* Select the required variation for editing the content

* [Rename your variation](#rename-variation)

* [Delete a Variation](#delete-variation)

>[!NOTE]
>
>See also [Composite data](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#composite-data).

### Create a Variation {#create-variation}

To create a Variation of your Content Fragment:

1. In the left panel, select the **plus sign** (**Create variation**) that is to the right of **Variations**.

   >[!NOTE]
   >
   >After creating your first variation, existing variations will be listed in the same panel.

   ![Content Fragment Editor - Create your first Variation](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-create-variation-01.png)

1. In the dialog, enter a **Title** for your variation, and a **Description** if wanted:

   ![Content Fragment Editor - Create Variation dialog](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-create-variation-02.png)

1. **Create** the variation. It appears in the list.

### Rename a Variation {#rename-variation}

To rename a **Variation**:

1. Select the required variation.

1. Open the **Properties** tab in the right panel.

1. Update the variation **Title**.

1. Either press **Return** or move to another field to auto-save the change. The title is updated in the **Variations** panel on the left.

### Delete a variation {#delete-variation}

To delete a Variation of your Content Fragment:

>[!NOTE]
>
>You cannot delete **Main**.

1. Select the Variation.

1. In the **Variation** panel, select the delete icon (Trash Can):

   ![Content Fragment Editor - Delete Variation icon](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-delete-variation.png)

1. A dialog opens. Select **Delete** to confirm the action.

## Edit Multi line text fields - Plain text or Markdown {#edit-multi-line-text-fields-plaintext-markdown}

**[Multi line text](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#data-types)** fields can have one of three formats:

* Plain Text
* [Markdown](/help/sites-cloud/administering/content-fragments/markdown.md)
* [Rich Text](#edit-multi-line-text-fields-rich-text)

Fields that are defined as either Plain Text or Markdown have a simple text box, without (on-screen) formatting options:

![Content Fragment Editor - Multi line text - full screen](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-multilinetext-plaintext-markdown.png)

## Edit Multi line text fields - Rich Text {#edit-multi-line-text-fields-rich-text}

For **[Multi line text](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#data-types)** fields that are defined as **Rich Text**, a comprehensive range of features is available:

* Edit the content; including format the text, select paragraph format, set paragraph alignment, insert links, select and insert references to image assets, add special characters and others
* [Full-screen editor](#full-screen-editor-rich-text) - toggle between full-screen and in-flow
* [Statistics](#statistics-rich-text)
* [Compare and Synchronize](#compare-and-synchronize-rich-text)

For example:

![Content Fragment Editor - Multi line text - full screen toggle](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-multilinetext-fullscreen-toggle.png)

>[!NOTE]
>
>Multi line text fields are also indicated by the appropriate [icon](#fields-datatypes-icons) in the **Fields** panel.

### Full-screen editor - Rich Text {#full-screen-editor-rich-text}

The full-screen editor offers the same editing options as when in-flow - but offers more space for the text.

For example:

![Content Fragment Editor - Multi line text - full screen](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-multilinetext-fullscreen.png)

### Statistics - Rich Text {#statistics-rich-text}

The action **Statistics** displays a range of information about the text in a Multi line field. 

For example:

![Content Fragment Editor - Statistics](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-multilinetext-statistics.png)

### Compare and Synchronize - Rich Text {#compare-and-synchronize-rich-text}

The action **Compare** is available for Multi line fields when you have a **Variation** open. 

This opens the Multi line field in full-screen and:

* displays the content for both **Main** and the current **Variation** in parallel, with any differences highlighted

* differences are indicated by color:

  * green indicates content added (to the variation)
  * red indicates content removed (from the variation)
  * blue indicates replaced text

* provides the **Sync** action, which synchronizes the content from **Main** to the current variation

  * if **Main** has been updated, then these changes will be transferred to the variation
  * if the variation has been updated, then these changes will be overwritten by the content from **Main**

  >[!CAUTION]
  >
  >Synchronization is only available to copy changes *from **Main** to the variation*.
  >
  >Transferring changes *from a variation to **Main*** is not available as an option.

For example, a scenario where the variation content had been completely rewritten, so a synchronization will replace that new content with the content from **Main**:

![Content Fragment Editor - Compare and Sync](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-multilinetext-compare.png)

## Manage References {#manage-references}

### Fragment References {#fragment-references}

[Fragment References](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#fragment-reference) can be used to:

* create a reference to an existing Content Fragment
* create a Content Fragment, and then reference it

#### Add a Fragment Reference {#add-a-fragment-reference}

Depending on the field definition in the Content Fragment Model you can add a single, or multiple (a predefined number) references:

![Content Fragment Editor - Add Fragment Reference options](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-fragment-references.png)

* when the minimum requirements are not fulfilled a message is shown
* add additional entries with both the **Add entry** and **Select existing** actions

  * **Select existing** opens the Fragment Advisor directly
  * **Add entry** allows you to directly enter a path to the fragment, to open the Fragment Advisor via **Browse content**, or to **[Create Content Fragment](/help/sites-cloud/administering/content-fragments/managing.md#creating-a-content-fragment)** and reference the new fragment

  The Fragment Advisor allows you to browse and select a Content Fragment:

  ![Content Fragment Editor - Fragment Advisor](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-fragment-reference-advisor.png)

  >[!NOTE]
  >
  >You are allowed to select only one fragment at a time.

* [select **Create new** to open the **Create** dialog](/help/sites-cloud/administering/content-fragments/managing.md#creating-a-content-fragment). Once created, this fragment will be referenced.

* once the maximum number of references for a field is reached, the options are disabled

### Content References {#content-references}

[Content References](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#content-reference) are used to reference other AEM content types, such as images, pages, and Experience Fragments.

In **Content Reference** fields you can:

* reference assets (such as [images](#reference-images), videos and others) that:

  * already exist in your local repository
  * reside in a remote repository

* reference [AEM Pages and Experience Fragments](#reference-pages-and-experience-fragments)
* reference either [local](#reference-local-assets) or [remote](#reference-remote-assets) repositories
* Use:

  * **Select existing**, 
  * or **Add entry** followed by **Browse content**, 
  
  to open the [Content Advisor](/help/assets/search-assets.md#asset-picker) to:

  * select the required content,

  * **Search with keywords**, 

  * **Upload** assets directly to the field; this avoids the need to use the **Assets** console to upload

  * Select the repository to use, either local or remote

  * Specify **Accept only specified content types**, to select the appropriate picker for **Assets**, **Content Fragments**, **Content Reference**. 

>[!NOTE]
>
>The content you select must be validated against the [field definition of the model](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#content-reference) of the current fragment. If the content selected does not validate, then an error message will be shown for the current field.

#### Add a Content Reference {#add-a-content-reference}

Depending on the field definition in the Content Fragment Model you can add a single, or multiple (a predefined number) references:

![Content Fragment Editor - Add Content Fragment options](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-references.png)

* when the minimum requirements are not fulfilled a message is shown
* add additional entries with both the **Add entry** and **Select existing** actions

  * **Select existing** opens the Content Advisor directly
  * **Add entry** allows you to directly enter a path to the content, or to open the Content Advisor via **Browse content**

* once the maximum number of references for a field is reached, the options are disabled

#### Reference Local Assets {#reference-local-assets}

To reference a local asset, you can:

* use the **Add entry** to specify your content path directly
* Open the Content Advisor from either **Select existing**, or **Add entry** followed by **Browse content**:

  ![Content Fragment Editor - browse](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-reference-browse.png)

  From the [Content Advisor](/help/assets/search-assets.md#asset-picker), you can:

  * select the assets you need
  * **Search with keywords**
  * **Upload** a new (local) asset; you can either browse or drag and drop the new asset file directly

  ![Content Fragment Editor - browse local content](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-reference-browse-local.png)

#### Reference Remote Assets {#reference-remote-assets}

To reference remote assets:

1. Open the Content Advisor from either **Select existing**, or **Add entry** followed by **Browse content**:

   ![Content Fragment Editor - browse](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-reference-browse.png)

1. From the [Content Advisor](/help/assets/search-assets.md#asset-picker) you can specify the remote **Repository** when browsing for assets:

   ![Content Fragment Editor - Select Asset from remote](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-reference-remote-select.png)

1. You can then:

   * select the assets you need, 
   * **Search with keywords**. 

1. After selecting the content, the **Repository** location can be seen in the information provided in the Content Reference field itself:

   ![Content Fragment Editor - Select Asset from remote](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-content-reference-remote-details.png)

##### Remote Assets - Limitations {#remote-assets-limitations}

There are some limitations when referencing remote assets:

* Only [Approved](/help/assets/approve-assets.md) assets are available for reference from a remote Asset repository.

* If a referenced asset is removed from the remote repository, this results in a broken Content Reference.

* All Delivery Asset Repositories to which the user has access are available for selection, the available list cannot be limited.

* Both the AEM instance and remote asset repository instances must be at the same version.

* Only a subset of the Asset metadata is exposed via either the Management API or the Delivery API endpoints for Content Fragments. For full metadata you must use the Asset Metadata API to retrieve the asset metadata details:

  * the individual asset metadata: [https://developer.adobe.com/experience-cloud/experience-manager-apis/api/stable/assets/delivery/#operation/getAssetMetadata](https://developer.adobe.com/experience-cloud/experience-manager-apis/api/stable/assets/delivery/#operation/getAssetMetadata)
  
  * get bulk metadata information using the search API: [https://developer.adobe.com/experience-cloud/experience-manager-apis/api/stable/assets/delivery/#operation/search](https://developer.adobe.com/experience-cloud/experience-manager-apis/api/stable/assets/delivery/#operation/search)

>[!NOTE]
>
>See also [AEM GraphQL API for use with Content Fragments - Dynamic Media for OpenAPI asset support (Remote Assets)](/help/headless/graphql-api/content-fragments.md#dynamic-media-for-openapi-asset-support)

#### Reference Images {#reference-images}

In **Content Reference** fields you can:

* reference image assets that already exist in your local repository

* reference image assets that reside in a remote repository

* use the Content Advisor to upload a new (local) asset, this avoids the need to use the Assets console to upload; you can either browse or drag and drop the new asset file directly

>[!NOTE]
>
>To directly upload an image to the **Content Reference** field, it must:
>
>* have a **Root Path** defined (in the [Content Fragment Model](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#content-reference)). This specifies where the image will be stored.
> * include **Image** in the list of accepted content types

#### Reference Pages and Experience Fragments {#reference-pages-and-experience-fragments}

To add references to AEM pages, Experience Fragments, or other such content types:

1. Select **Add entry**.

1. Add the required path in the input field.

1. Confirm with **Add**.

>[!NOTE]
>
>This should not be used for references to:
>
>* Content Fragments - use a [Fragment Reference](#fragment-references)
>* Images - use [Reference Images](#reference-images)

### View Parent References {#view-parent-references}

Selecting the link icon in the top toolbar opens a list of all parent references. 

For example:

![Content Fragment Editor - Show References](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-show-references-link.png)

A window opens, listing all related references. To open a reference, select the name or title, or the link icon. 

For example:

![Content Fragment Editor - Show References](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-show-references.png)

## MSM in the editor {#msm-in-the-editor}

You can [reuse Content Fragments using MSM](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md). Several features in the editor help with this.

### Cancel, and revert to, inheritance {#cancel-and-revert-to-inheritance}

Inheritance is the mechanism where content can be automatically pushed from one fragment to another. Inherited fields, and variations, can be the product of [Multi-Site Management](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md).

You can cancel (then revert to) the inheritance. Depending on the context, this can be available for a variation, or an individual field, if the fragment is part of a live copy.

For example:

* Cancel inheritance

  ![Cancel inheritance icon](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-cancel-inheritance.png)

* Revert to inheritance (if inheritance is already canceled)

  ![Revert to inheritance icon](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-revert-to-inheritance.png)

>[!CAUTION] 
>
> For Composite fields inheritance can only be broken for top-level fields. 
>
>* Inheritance for an entire composite field can be broken.
>* Breaking inheritance for individual fields within composite items is not supported.

### Live Copy details and actions {#live-copy-details-and-actions}

From the right hand information panel you can select the **Live Copy** tab to show details of any live copies the fragment is involved in.

You can also trigger various actions for either the source or the live copy. See [reuse Content Fragments using MSM](/help/sites-cloud/administering/content-fragments/msm-for-content-fragments.md) for further details.

![Information panel - Live Copy details](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-live-copy-details.png)

## Edit a Composite field {#edit-a-composite-field}
  
When you open a fragment that contains a Composite field you see a panel-style rendering for the Composite field, not an inline form. 

Use:

* Remove and Reorder controls for multi-value Composites.
* The **Create Composite** option to create a new instance for multi fields. 
* The variation selector at the top level. Once a variation is chosen, the entire nested Composite tree reflects that variation. Items can differ in count and content between variations.

![Content Fragments editor - Composite field](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-composite.png)

Selecting the **Open Composite** (link) icon in the Composite item opens its fields in a dedicated editor area within the same browser session. 

Use:

* The breadcrumb icons in the top toolbar to navigate back to the fragment content.
* The right panel to view information about the Composite field.

  >[!NOTE]
  >
  >If you select other tabs from the right panel you return to the fragment content.

![Content Fragments editor - edit Composite field](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-composite-edit.png)

>[!NOTE]
>
>The original Touch UI Fragment Editor will block editing of Composite fields.

## View Workflows {#view-workflows}

The editor provides an option to show details about ongoing and completed [workflows](#view-workflows) that have been applied to the fragment.

>[!NOTE]
>
>The option is for information only.

Select the icon from the top toolbar: 

![Content Fragments editor - Workflows icon](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-editor-workflows-icon.png)

A dialog opens that shows detailed information about workflows (past and current) for the fragment:

![Content Fragments editor - Workflows dialog](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-editor-workflows-dialog.png)

Failed workflows are marked. Selecting the icon opens an additional dialog with information about the failure:

![Content Fragments editor - Failures in the Workflows dialog](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-editor-workflows-dialog-failure.png)

>[!NOTE]
>
>If the workflow fails when publishing a Content Fragment, a toast message for the failure is triggered. The toast message contains a link to open the dialog, so you can see the cause of the failure.

## View and edit Properties, Metadata and Tags {#view-and-edit-properties-metadata-and-tags}

In the properties tab of the right panel, properties, metadata and tags can be viewed and edited. 

>[!NOTE]
>
>For more information see [Properties, Tags and Metadata](/help/sites-cloud/administering/content-fragments/properties-tags-and-metadata.md).

### View Properties, Metadata and Tags {#view-properties-tags}

In the Properties panel there are two tabs:

* **Basic** shows the properties of the Content Fragment
  * Tags are also shown under **Basic**
* **Metadata** show the metadata according to the user defined forms
  You can define the metadata structure using [metadata forms](#metadata-forms). If you have not defined and assigned your own form, the **default** is used.

>[!NOTE]
>
>It is possible for both Properties and Metadata to have fields with the same name. These fields are distinct.

The properties can be either:

* for the **Content Fragment** - if **Main** is currently selected
* for a specific **Variation**

![Content Fragment Editor - Properties](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-properties.png) 

### Edit Properties and Tags {#edit-properties-tags}

In the properties tab (right panel) you can also edit:

* **Title**
* **Description**
* **Tags**: using the drop-down list, or the selection dialog

  ![Content Fragment Editor - Manage Tags](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-edit-tags.png) 

### Open the Content Fragment Model {#open-content-fragment-model}

When you have **Main** selected, the name of the underlying Content Fragment Model is shown in the properties section. Selecting the link icon, opens the model in a separate tab.

For example:

![Content Fragment Editor - open Content Fragment Model](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-open-model.png)

## Version History {#version-history}

Each Content Fragment has a history as new versions are created over time. New versions are created:

* when you publish your fragment
* when you manually create a new version

In the **Version history** tab of the editor you can view the history, together with the details of specific versions. You can also create a new version, compare versions, and revert to a selected version.

### View the Version History {#view-version-history}

When you select the **Version history** tab of the right panel, details of the current, and previous, versions are shown. Select a specific version to show the details.

![Content Fragment Editor - Version History Overview](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-overview.png)

### Create a Version {#create-a-version}

To open the **Create Version** dialog use the `+` icon at the top of the **Version history** tab of the editor. 

Here you can specify a **Label** and **Comment**:

![Content Fragment Editor - Create Version](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-create.png)

### Compare Version {#compare-version}

For a content fragment you can compare a previous version against the current version.

To compare a previous version to the current:

1. Select the three dots icon next to the version.

1. Select **Compare**. 

![Content Fragment Editor - Version History Compare](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-compare.png)

This opens up a view that displays differences between the current version of the content, and the selected previous version of the content fragment. From the **Variations with changes** drop-down, you can select to see differences from the Main content and/or content from a Variation. 

Differences are indicated by color:

* Green: indicates content added (to the current version)
* Red: indicates content removed (from the current version)

You can also select to **Revert** to the older version, or **Close** the dialog.

![Content Fragment Editor - Version History Compare Versions](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-compare-versions.png)

### Revert to a Version {#revert-version}

You can revert to any version. 

To revert to a specific version:

1. Select the three dots icon next to the required version.

1. Select **Revert**:

   ![Content Fragment Editor - Version History Revert](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-revert.png)

1. Confirm the action:

   ![Content Fragment Editor - Version History Revert](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-version-history-revert-confirm.png)

## View the Language Copies {#view-language-copies}

In the **Language properties** tab details of any related language copies are shown. Selecting a link icon, opens the copy in a separate tab.

For example:

![Content Fragment Editor - open Language Copy](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-open-language-copies.png)

>[!NOTE]
>
>For more details about translating a Content Fragment, and creating language copies, see the [AEM Headless Translation Journey](/help/journey-headless/translation/overview.md).

## Commenting on your Fragment {#commenting-on-your-fragment}

To enable you to collaborate in-product and in-context, the **Comments** tab in the right panel provides the following capabilities:

* Add a new comment
* Tag specific users in a comment
  * They will receive a notification, with a link to open the fragment directly
* Like an existing comment
* Reply to a comment
* Format your comments; basic formatting is available
* Perform a text search through existing comments
* Edit an existing comment
* Copy the body text
* Delete comments

![Content Fragment Editor - Comments tab](/help/sites-cloud/administering/content-fragments/assets/cf-authoring-comments.png)

>[!NOTE]
>
>These comments are not visible as [Annotations in the original editor](/help/assets/content-fragments/content-fragments-managing.md#annotating-a-content-fragment), nor in the [Timeline of the Assets console](/help/assets/content-fragments/content-fragments-managing.md#timeline-for-content-fragments).

## Preview your Fragment {#preview-content-fragment}

The Content Fragment editor provides authors with two options to preview their fragments. 

Both options are available using **Preview** in the top toolbar:

* **Application**

  * Select this option to launch the [external application (in a separate tab) to render the Content Fragment](/help/sites-cloud/administering/content-fragments/preview.md#preview-in-an-application). 

* **Template**

  * This option allows you to preview your Content Fragment with **[Visualization (HTML) Templates](#preview-with-visualization-html-templates)**.

## Publish your Fragment {#publish-content-fragment}

You can **Publish** your fragment to either your:

* Preview instance
* Publish instance

You can publish your fragment from either the editor, or the console. See [Publishing and Previewing a Fragment](/help/sites-cloud/administering/content-fragments/managing.md#publishing-and-previewing-a-fragment) for full details.

## Unpublish your Fragment {#unpublish-content-fragment}

You can also **Unpublish** your fragment from either your:

* Preview instance
* Publish instance

You can unpublish your fragment from either the editor, or the console. See [Unpublishing a fragment](/help/sites-cloud/administering/content-fragments/managing.md#unpublishing-a-fragment) for full details.

## Fields, Data Types and Icons {#fields-datatypes-icons}

The **Fields** panel lists all fields within the Content Fragment. The icon indicates the **[Data Type](/help/sites-cloud/administering/content-fragments/content-fragment-models.md#data-types)**:

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td><p><b>Single line text</b></p> </td>
   <td><p> <img src="assets/cf-authoring-single-line-text-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Multi line text</b></p> </td>
   <td><p> <img src="assets/cf-authoring-multi-line-text-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Number</b></p> </td>
   <td><p> <img src="assets/cf-authoring-number-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Boolean</b></p> </td>
   <td><p> <img src="assets/cf-authoring-boolean-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Date and time</b></p> </td>
   <td><p> <img src="assets/cf-authoring-date-time-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Enumeration</b></p> </td>
   <td><p> <img src="assets/cf-authoring-enumeration-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Tags</b></p> </td>
   <td><p> <img src="assets/cf-authoring-tags-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Content Reference</b></p> </td>
   <td><p> <img src="assets/cf-authoring-content-reference-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Fragment Reference</b></p> </td>
   <td><p> <img src="assets/cf-authoring-fragment-reference-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>JSON Object</b></p> </td>
   <td><p> <img src="assets/cf-authoring-json-icon.png"> </p></td>
  </tr>
  <tr>
   <td><p><b>Tab Placeholder</b></p><p>Although not represented by an actual icon, a <b>Tab Placeholder</b> is represented in the left panel. <br>It is also represented in the central panel, either horizontally as shown, or in a drop-down list (when there are too many to show horizontally).</p> </td>
   <td><p> <img src="assets/cf-authoring-tab-icon.png"> </p></td>
  </tr>
 </tbody>
</table>

## Good to know {#good-to-know}

* To edit a Content Fragment you need [the appropriate permissions](/help/implementing/developing/extending/content-fragments-customizing.md#asset-permissions). Contact your system administrator if you are experiencing issues.

  For example, if you do not have `edit` permissions the editor will be read-only.

* The Content Fragment, and its variations, has Properties and Metadata. It is possible for both Properties and Metadata to have fields with the same name. These fields are distinct and are displayed and (when possible) edited in the appropriate tab of the right hand Properties panel.

  It is also possible for the user to define fields in the Content Fragment Model with the same name as property or metadata fields. These fields in the model are content and are distinct from both Properties and Metadata. These fields are created in the model and updated in the central panel of the editor.

  For example, fields named **Title** and **Description** can occur in all.

* See the Assets documentation for full information about the [original Content Fragment editor](/help/assets/content-fragments/content-fragments-variations.md) - it is available from both the **Assets** console and the **Content Fragments** console.

* Your project team can configure and customize the editor if necessary. For further details see:

  * [Customizing the Content Fragment Console and Editor](/help/implementing/developing/extending/content-fragments-console-and-editor.md)
  * [Content Fragments - Cloud Configurations](/help/implementing/developing/extending/content-fragments-cloud-configurations.md)

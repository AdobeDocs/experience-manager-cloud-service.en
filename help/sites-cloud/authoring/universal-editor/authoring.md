---
title: Authoring Content with the Universal Editor
description: Learn how easy and intuitive it is for content authors to create content using the Universal Editor.
badgeSaas: label="AEM Sites" type="Positive" tooltip="Applies to AEM Sites)."
exl-id: 15fbf5bc-2e30-4ae7-9e7f-5891442228dd
solution: Experience Manager Sites
feature: Authoring
role: User
product_v2:
  - id: c45915cf-e157-4af7-a80d-97b905bcb3a5
    internal-label: Experience Manager Sites
feature_v2:
  - id: e2c1b6d3-bb7e-4fe8-8c72-f7b403298e91
    internal-label: Authoring
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
---

# Authoring Content with the Universal Editor {#authoring}

Learn how easy and intuitive it is for content authors to create content using the Universal Editor.

## Introduction {#introduction}

The Universal Editor enables editing any aspect of any content in any implementation so you can deliver exceptional experiences and increase content velocity.

To do this, the Universal Editor provides content authors with an intuitive UI that requires minimal training to simply be able to jump in and begin editing content. This document describes the authoring experience of the Universal Editor.

>[!NOTE]
>
>This document assumes you are already familiar with how to access and navigate the Universal Editor. If you are not, see [Accessing and Navigating the Universal Editor.](/help/sites-cloud/authoring/universal-editor/navigation.md)

>[!TIP]
>
>For a more detailed introduction to the Universal Editor, see [Universal Editor Introduction.](/help/implementing/universal-editor/introduction.md)

## Editing Content {#editing-content}

Editing content is simple and intuitive. As you mouse over content in the editor, editable content is highlighted with a thin, light blue outline and a badge.

![Editable content is highlighted by a light blue box](assets/editable-content.png)

Tapping or clicking the highlighted content is selected and the thin, light blue outline becomes a dark blue outline with a badge.

![Selected content is highlighted by a dark blue box](assets/selected-content.png)

>[!TIP]
>
>By default, tapping or clicking on content selects it for editing. If you want to navigate your content by following links, switch to [preview mode.](/help/sites-cloud/authoring/universal-editor/navigation.md#preview-mode)

Depending on the content you select, you may have different in-place editing options and additional information and options for the content in the [properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail)

### Context Menu {#context-menu}

Every piece of editable content is badged with the type of content it is. 

You can click this badge for quick access to a context menu with edit actions. Right-clicking a non-selected editable item automatically selects it and also opens the context menu.

![Editable badge options](assets/editable-badge.png)

### Editing Plain Text {#edit-plain-text}

You can edit the text in place by double-clicking or double-tapping the component.

![Editing content](assets/editing-content.png)

The thin, light blue outline turns to a dark blue outline to indicate selection and a cursor appears. Make your changes and then press enter/return or select outside of the text box to save your changes.

When you select the text component, its details are shown in the [properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail) You can also edit the text in the panel.

![Editing text in the properties panel](assets/ue-editing-text-component-rail.png)

Also, details on your text are available in the properties panel. Changes are automatically saved once focus leaves the edited field in the properties panel.

### Editing Rich Text {#edit-rich-text}

You can edit the text in place by double-clicking or double-tapping the component.

![Editing a rich text component](assets/rich-text-editing.png)

For your convenience, formatting options and details on your text are available in two places.

#### The Rich Text Context Menu {#rich-text-context-menu}

A context menu opens above the rich text block and offers basic formatting options in context. Due to space limitations, some options may be hidden behind the ellipsis button.

![Rich text context menu](assets/rich-text-context-menu.png)

Changes are automatically saved once focus leaves the edited field.

#### The Properties Panel {#properties-rail}

The [properties panel](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail) shows an entry for the selected rich text component.

![Rich text component in the properties panel](assets/rich-text-properties-panel.png)

#### The Modal Editor {#modal-editor}

Tap the entry in [the properties panel](#properties-rail) to open a modal editor which offers a larger canvas to edit the rich text.

![Rich text editing dialog](assets/rich-text-canvas.png)

Tap or click **Cancel** or **Done** to discard or save the changes, respectively. You can also press the escape key to save changes and close the dialog.

#### Rich Text Formatting Options {#formatting-options}

The rich text editor (RTE) of the Universal Editor allows the author to apply standard text formatting. The following options are available.

* **Paragraph Style**
  * Paragraph, h1-h6, code
* **Bold**
* **Italic**
* **Underline**
* **Strikethrough**
* **Inline code**
* **Text Color**
  * Opens a color palette where you can select a color or specify a hex value
  * Only available in the modal editor, not in-context
* **Superscript**
* **Subscript**
* **Bullet list**
  * Use the tab key to indent and shift+tab to outdent.
* **Ordered list**
  * Use the tab key to indent and shift+tab to outdent.
* **Link**
  * Specify a URL or use the Content Browser to select a path within AEM.
* **Unlink**
  * Remove link from selected text.
* **Image**
  * Specify a URL or use the [Content Advisor](/help/assets/integrate-adobe-non-adobe-applications.md) to select an asset from AEM.
* **Table**
  * Use the drop-down to insert a new table of the selected number of columns and rows or insert and remove new columns/rows.
* **Alignment**
  * **Align Left**
  * **Align Center**
  * **Align Right**
  * **Align Justify**
* **Right to Left**
* **Left to Right**
* **Indent**
* **Outdent**
* **Paste as Text**
  * Remove formatting from text on your clipboard before pasting into the Universal Editor.
* **Special Character** 
  * Insert a special character into your text.
* **Remove All Formatting**
  * Remove all formatting options from the selected text.
* **Find and replace** to find occurrences of specified text in the RTE and optionally replace with different text
  * **Find** field: String to search for
  * **Replace** field: String to replace the **Find** string with
  * **Match case**: Make search of **Find** string case-sensitive (default is case-insensitive)
  * **Find** button: Find the next occurrence of the **Find** string
  * **Replace** button: Replace the next occurrence of the **Find** string
  * **Replace all**: Replace all occurrences of the **Find** string with the **Replace** string

Depending on your back end, the options available by default may vary. The RTE can be configured to hide options or show additional options depending on authors' needs. Please see the document [Configuring the RTE for the Universal Editor](/help/implementing/universal-editor/configure-rte.md) for more information.

### Editing Media {#edit-media}

You can view its details in the [properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail)

![Editing media](assets/ue-edit-media.png)

1. Tap or click the preview of the selected image in the properties panel.
1. The [Content Advisor](/help/assets/integrate-adobe-non-adobe-applications.md) window opens to allow you to select an asset.
1. Select to select a new asset.
1. Select **Select** to return to the properties panel where the asset was replaced.

Changes are saved to your content automatically.

## Update images with Coworker

On Edge Delivery Services (EDS) sites using the Crosswalk integration and AEM Assets, you can use Coworker in the Universal Editor side panel to find and replace an image in a selected component. Coworker updates the selected component with the AEM Assets delivery URL.

Before using this functionality, update the site's client-side scripts as described below. These changes are required for AEM Assets delivery URLs to render as images on the EDS site.

### Configure the site scripts

EDS sites use client-side scripts to control how page content is rendered. Add the following changes to the site's scripts so that AEM Assets delivery URLs are rendered as images, including when Coworker updates an image.

#### Render linked images in `scripts/scripts.js`

Add the following function to `scripts/scripts.js`:

```js
const IMAGE_HREF_RE = /\.(?:avif|webp|png|jpe?g|gif|svg)$/i;

export function decorateLinkedPictures(container) {
  container.querySelectorAll('a[href]').forEach((link) => {
    const href = link.getAttribute('href');
    const url = new URL(href, window.location.href);
    if (!IMAGE_HREF_RE.test(url.pathname)) return;
    const text = link.textContent.trim();
    const picture = document.createElement('picture');
    const img = document.createElement('img');
    img.src = url.href;
    img.alt = text === href || text === url.href ? '' : text;
    img.loading = 'lazy';
    picture.append(img);
    moveInstrumentation(link, img);
    link.replaceWith(picture);
  });
}
```

Call `decorateLinkedPictures` as the first line of `decorateMain()`:

```js
export function decorateMain(main) {
  decorateLinkedPictures(main);
  decorateIcons(main);
  buildAutoBlocks(main);
  decorateSections(main);
  decorateBlocks(main);
  decorateButtons(main);
}
```

#### Handle image updates in `scripts/editor-support.js`

Import `decorateLinkedPictures` from `scripts.js`:

```js
import { decorateButtons, decorateMain, decorateLinkedPictures } from './scripts.js';
```

In `applyChanges()`, call `decorateLinkedPictures` on the updated content before decorating it.

- **Block branch:** Call `decorateLinkedPictures(newBlock)` before `decorateButtons(newBlock)`.
- **Section branch:** Call `decorateLinkedPictures(newSection)` before `decorateButtons(newSection)`.
- **Default-content branch:** Call `newElements.forEach((el) => decorateLinkedPictures(el))` before `element.replaceWith(...newElements)`.

#### Preserve AEM Assets delivery URLs

Blocks that pass images through `createOptimizedPicture` must skip images served from another origin. The site cannot resize AEM Assets delivery-tier URLs.

For example, in `blocks/cards/cards.js`, update the image processing code as follows:

```js
ul.querySelectorAll('picture > img').forEach((img) => {
  if (new URL(img.src, window.location.href).origin !== window.location.origin) return;
  const optimizedPic = createOptimizedPicture(img.src, img.alt, false, [{ width: '750' }]);
  moveInstrumentation(img, optimizedPic.querySelector('img'));
  img.closest('picture').replaceWith(optimizedPic);
});
```

Apply the same origin check to any custom block that calls `createOptimizedPicture` on authored images.

### Replace and transform an image using Coworker

After the required site script changes are in place, use Coworker from the Universal Editor side panel to find and replace images or request a different rendition of an image.

1. Open the EDS page in the Universal Editor.
1. Select the image component you want to update.
1. Open the Coworker side panel.
       ![Screenshot of an image component selected in the Universal Editor](/help/assets/assets/coworker-image-update-01.png)

1. Ask Coworker to find suitable images. For example:

   `get me some approved coffee images`

   You can also search for unapproved assets. For example:

   `get me some unapproved coffee images`

   For more information, see [Content Discovery Agentic Capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/discovery/use-cases).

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

   For more information, see [Content Optimization Agentic Capabilities](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/ai-in-aem/agentic-capabilities/content-advisor/content-optimization/use-cases).

1. If prompted, allow Coworker to use the `updateContent` tool to update the selected component.

   ![Screenshot of the updateContent permission prompt](/help/assets/assets/coworker-image-update-04.png)

1. Confirm that the new image appears in the selected component in the Universal Editor.

   ![Screenshot of the updated image in the Universal Editor](/help/assets/assets/coworker-image-update-05.png)

1. Select Publish in the Universal Editor to publish the updated page.

### Verify the image update

Confirm that:

* The selected component displays the replacement image in the Universal Editor.
* The component uses the AEM Assets delivery URL for approved assets or the author DAM path for unapproved assets.
* The change is saved in the Universal Editor before publishing the page.

### Editing Content Fragments {#edit-content-fragment}

If you select a [Content Fragment](/help/sites-cloud/administering/content-fragments/overview.md), you can edit its details in the [properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail)

![Editing a Content Fragment](assets/ue-edit-cf.png)

The fields defined in the content model of the selected Content Fragment are displayed and editable in the properties panel.

If you select a field that is related to a Content Fragment, the Content Fragment loads in the components panel and the field is automatically scrolled to.

Changes are automatically saved once focus leaves the edited field in the properties panel.

If you want to edit your Content Fragment in the [Content Fragment editor](/help/sites-cloud/administering/content-fragments/authoring.md) instead, tap or click the [**Open in CF Editor** button](/help/sites-cloud/authoring/universal-editor/navigation.md#edit) in the properties panel.

>[!TIP]
>
>Use the hot key `e` to edit the selected Content Fragment in the Content Fragment editor.

Depending on the needs of your workflow, you may want to edit the Content Fragment in the Universal Editor or directly in the Content Fragment editor.

>[!NOTE]
>
>The Universal Editor [validates Content Fragment fields based on their models](/help/assets/content-fragments/content-fragments-models.md#validation) allowing you to enforce data integrity rules such as regex patterns and uniqueness constraints.
>
>This ensures that your content meets specific business requirements before it's published.

### Adding Components to Containers {#adding-components}

1. Select a container component in the [content tree](/help/sites-cloud/authoring/universal-editor/navigation.md#content-tree-mode) or in the editor.

   ![Selecting a component to add to a container](assets/ue-add-component.png)

1. You can then either:

   * Select the **Add** icon in the properties panel.

     ![Select add icon](assets/add-icon.png)
  
   * Select the **Add** option in the context menu.

     ![Add from context menu](assets/add-from-context-menu.png)

1. The component picker dialog opens. 
   * Use the left column to filter components by category or use the search to filter by name.
   * Click the component name in the right column to insert it into the container.
   * If only one component is allowed in the container, it is inserted automatically.
   * Click outside of the picker to cancel component insertion.

   ![Component picker](assets/component-picker.png)

The component is inserted into the container and can be edited in the editor.

>[!TIP]
>
>Use the hot key `a` to add a component to the selected container.

### Duplicating Components in Containers {#duplicating-components}

1. Select a component in a container using the [content tree](/help/sites-cloud/authoring/universal-editor/navigation.md#content-tree-mode) or the editor.

1. You can then either:

   * Select the **Duplicate** icon in the properties panel.

     ![Selecting a component to add to a container](assets/ue-duplicate-component.png)

   * Select the **Duplicate** option from the context menu.

     ![Duplicate from context menu](assets/duplicate-from-context-menu.png)

The component is duplicated and inserted below the selected component.

### Deleting Components from Containers {#deleting-components}

1. Select a component in a container in the [content tree](/help/sites-cloud/authoring/universal-editor/navigation.md#content-tree-mode) or in the editor.
1. You can then either:
   * Select the **Delete** icon in the properties panel.

     ![Deleting a component](assets/ue-delete-component.png)
   * Select the **Delete** option in the context menu.
     ![Delete from the context menu](assets/delete-from-context-menu.png)

The selected component deleted.

>[!TIP]
>
>Use the hot key `Shift+Backspace` to delete the selected component from its container.

### Reordering and Moving Components {#reordering-components}

You can move and reorder components using drag-and-drop, the context menu, or the content tree.

>[!NOTE]
>
>Components can only be moved between containers if the target containers [component filter](/help/implementing/universal-editor/filtering.md) allows the selected component.

#### Move Components with Drag-and-Drop {#drag-and-drop-move}

1. Click and drag the component you wish to move.
   * As you mouse over the destination, the editor will show you where the component will be placed if you drop it with a horizontal blue line.
   ![Drag-and-drop a component to move it](assets/drag-and-drop-component-move.png)
1. Drop the component to relocate it.

#### Move Components with the Context Menu {#move-context-menu}

1. Right-click on a component or click on the selected component's badge to open the [context menu.](#context-menu)
1. Select the move option desired.
   * Move to top
   * Move up
   * Move down
   * Move to bottom
   ![Move options in context menu](assets/move-options-in-conext-menu.png)

The component is moved in both the editor and the content tree.

>[!TIP]
>
>Use the hot keys `Command-U` or `Shift-Command-U` to move up or to the top, respectively.
>Use the hot keys `Command-J` or `Shift-Command-J` to move down or to the bottom, respectively.

>[!NOTE]
>
>The context menu options can only move components within their containers. If you wish to move components between containers, [use the content tree.](#reorder-content-tree)

#### Move Components with the Content Tree {#reorder-content-tree}

1. If not already in [content tree mode](/help/sites-cloud/authoring/universal-editor/navigation.md#content-tree-mode), switch to it.
1. Select a container component in the content tree or in the editor.
1. Select the chevron icon of the container to expand its contents in the content tree.
1. Drag handle icons next to the components within the container show that you can rearrange them. Drag the components to reorder them within the container.

   ![Reordering components](assets/ue-reordering-components.png)
   
1. The dragged component is grayed in the content tree, while your insertion point is represented by a blue line. Release the component to place it in its new location.

The components are reordered in both the content tree and in the editor.

### Undo and Redo {#undo-redo}

Select the Undo or Redo buttons to undo or redo the last edit in the editor.

![Undo icon](assets/undo.png)
![Redo icon](assets/redo.png)

* Undoing and redoing can be performed for edits done in context, edits done via the Properties panel, as well as adding, duplicating, moving, and deleting blocks.
* Undo and redo is limited to the current browser session.

>[!TIP]
>
>Use the hot key `Command-Z` or `Shift-Command-Z` to undo or redo, respectively.

### Copy and Paste {#copy-paste}

You can copy and paste components that are within [containers.](/help/implementing/universal-editor/field-types.md#container) This is possible only if the target container has no [filters configured](/help/implementing/universal-editor/filtering.md) or has filters that allow the component to be pasted.

Copy and paste can be on the same browser tab or between browser tabs, provided the tabs are already open. You can not copy an item and then open a new browser tab to paste it.

![Copy icon](assets/copy.png)
![Paste icon](assets/paste.png)

1. Select a component either within the editor or in the content tree.
1. You can then either:
   * Click the **Copy** icon in the [properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-panel)
     ![Copy from panel](assets/copy-from-panel.png)
   * Select the **Copy** option in the context menu.
     ![Copy from context menu](assets/copy-from-context-menu.png)
1. Select the component _after_ which you wish to paste the copied component.
1. You can then either:
   * Tap or click **Paste** in the properties panel.
     ![Paste from panel](assets/paste-from-panel.png)
   * Select **Paste** in the context menu.
     ![Paste from context menu](assets/paste-from-context-menu.png)

The copied component is pasted _after_ the selected component.

>[!TIP]
>
>Use the hot key `Command-C` or `Command-V` to copy or paste, respectively.

## Previewing Content {#previewing-content}

When you are finished editing content, you often want to navigate it to see how it looks in the content of other pages. In [preview mode](/help/sites-cloud/authoring/universal-editor/navigation.md#preview-mode) you can click links to navigate your content as a reader would. The content is rendered in the editor as it would be published.

In preview mode, tapping or clicking on content reacts as it would to a reader of the content. If you want to select the content for editing, toggle out of [preview mode.](/help/sites-cloud/authoring/universal-editor/navigation.md#preview-mode)

## Optional Toolbar Features {#toolbar-options}

Additional features are available as extensions to the Universal Editor to help you further manage your pages and content. [These extensions must be enabled in your program by an administrator](/help/implementing/universal-editor/extending.md) before they are visible to you as a content author in [the Universal Editor toolbar.](/help/sites-cloud/authoring/universal-editor/navigation.md#universal-editor-toolbar)

### Inheritance {#inheritance-extension}

Inheritance is the mechanism where content can be linked such that changing one automatically changes the other.

Using the Universal Editor, you can cancel inheritance for content by simply updating the content. The editor automatically disables inheritance for all changes made by authors on that page, ensuring that modified content is retained when updates are synchronized from the blueprint.

For more details on how inheritance works using the Universal Editor, see [Content Inheritance in the Universal Editor.](/help/sites-cloud/authoring/universal-editor/inheritance.md)

The **Inheritance Installed** icon in the Universal Editor toolbar shows that inheritance is still active for the selected component.

![Inheritance installed icon](assets/inheritance-installed-icon.png)

Tap or click the icon to break inheritance for the selected component. Inheritance is automatically broken if you edit the component.

The **Inheritance Broken** icon shows that inheritance has been broken for the selected component.

![Inheritance broken icon](assets/inheritance-broken-icon.png)

Tap or click the icon to reinstate inheritance for the selected component. You will need to reload the page to refresh the content in order to show the inherited content.

>[!NOTE]
>
>The **Inheritance Installed** and **Inheritance Broken** icons only display when a component has been selected and the page is based on a blueprint.

>[!NOTE]
>
>Inheritance only works for pages, not Content Fragments.

### Accessing Page Properties {#page-properties}

The **Page Properties** button allows quick access to the [AEM Page Properties window](/help/sites-cloud/authoring/sites-console/page-properties.md) for the page currently being edited.

![Page properties icon](assets/page-properties-icon.png)

Tap or click the **Page Properties** icon in the Universal Editor toolbar to open the page properties for the page in a new browser tab.

>[!NOTE]
>
>* The **AEM Page Properties** button only works for pages, not Content Fragments.
>* The button is shown only when the remote page has a [connection with protocol](/help/implementing/universal-editor/component-definition.md#plugins) `aem` or `xwalk` and a unique page path can be resolved from the current editable.

### Open in Site Admin {#sites-console}

The **Open in Site Admin** button allows quick access to the [Sites Console of AEM](/help/sites-cloud/authoring/sites-console/introduction.md) (or the [Experience Fragments console](/help/sites-cloud/authoring/fragments/experience-fragments.md) for `/content/experience-fragments` paths) to show you where the page you are currently editing exists in your content structure. This allows you to navigate the site tree or perform page-level actions in the console.

![Open in site admin icon](assets/open-in-site-admin-icon.png)

Tap or click the icon to open the Sites Console in a new browser tab, navigated to the page currently in the editor.

The button is hidden for DAM paths (`/content/dam`) and when no unique AEM page can be determined from the current editables.

### Locking and Unlocking Pages {#locking-pages}

The **Unlocked** and **Locked by** icons display the current lock status of the page in the editor and allows you to [lock or unlock the page.](/help/sites-cloud/authoring/sites-console/managing-pages.md#locking-a-page)

The **Unlocked** icon in the Universal Editor toolbar shows that the page currently in the editor is not locked.

![Unlocked icon](assets/unlocked-icon.png)

Tap or click the icon to lock the page.

The **Locked by** icon in the Universal Editor toolbar shows that the page currently in the editor is locked. Hover your mouse over the icon for a tooltip indicating the user who locked the page.

![Locked icon](assets/locked-icon.png)

If you are the user who locked the page, you can tap or click the icon to unlock it.

>[!NOTE]
>
>The **AEM Page Lock** feature only works for pages, not Content Fragments.

### Workflows {#workflows}

The **Workflows** icon allows you to [start a workflow](/help/sites-cloud/authoring/workflows/overview.md) on the page currently in the editor.

![Workflows icon](assets/workflows-icon.png)

Tap or click the **Workflows** icon in the Universal Editor toolbar to open the **Start a workflow** modal. The window lists the possible content to which you can apply a workflow.

![Start a workflow modal](assets/start-a-workflow.png)

1. In the **Workflow Model** drop down, select the workflow to apply.
1. Provide a description for the workflow in the **Name** field.
1. In the **Content to include in workflow** list, use the checkboxes to define which content to include in the workflow.
1. Tap or click **Start Workflow** to start the workflow or **Close** to abort.

### Local Developer Login {#developer-login}

The **Local Developer Login** icon is useful for developers who are developing locally, enabling a convenient way to authenticate to a local AEM SDK for testing purposes.

![Developer login icon](assets/developer-login-icon.png)

Tap or click the **Local Developer Logon** icon in the Universal Editor toolbar to provide your local login credentials to sign into your local AEM SDK.

![Developer login modal](assets/developer-login.png)

## Optional Properties Panel Features {#properties-panel-options}

Additional features are available as extensions to the Universal Editor to help you further manage your page content. [These extensions must be enabled in your program by an administrator](/help/implementing/universal-editor/extending.md) before they are visible to you as a content author in [the Universal Editor properties panel.](/help/sites-cloud/authoring/universal-editor/navigation.md#properties-rail)

### Generate Variations {#generate-variations}

The **Generate Variations** extension allows you to use generative artificial intelligence (AI) to create variations for your content directly in the properties panel.

![Generate variations icon](assets/generate-variations-icon.png)

Tap or click the **Generate Variations** icon in the Universal Editor properties panel to receive recommendations and create variations. Please see the document [Generate Variations - Integrated in AEM Editors](/help/generative-ai/generate-variations-integrated-editor.md) for more details on how generating variations works.

For information on how to enable this extension, [please see the Extension Manager documentation.](https://developer.adobe.com/uix/docs/extension-manager/feature-highlights/#enablingdisabling-extensions)

## Additional Resources {#additional-resources}

To learn how to publish content with the universal editor, please see this document.

* [Publishing Content with the Universal Editor](publishing.md) - Learn how the Universal Editor publishes content and how your apps can handle the published content.

To learn more about the technical details of the Universal Editor, please see these developer documents.

* [Universal Editor Introduction](/help/implementing/universal-editor/introduction.md) - Learn how the Universal Editor enables editing any aspect of any content in any implementation so you can deliver exceptional experiences and increase content velocity.
* [Getting Started with the Universal Editor in AEM](/help/implementing/universal-editor/getting-started.md) - Learn how to get access to the Universal Editor and how to start instrumenting your first AEM app to use it.
* [Universal Editor Architecture](/help/implementing/universal-editor/architecture.md) - Learn about the architecture of the Universal Editor and how data flows between its services and layers.
* [Attributes and Types](/help/implementing/universal-editor/attributes-types.md) - Learn about the data attributes and types that the Universal Editor requires.
* [Universal Editor Authentication](/help/implementing/universal-editor/authentication.md) - Learn how the Universal Editor authenticates.


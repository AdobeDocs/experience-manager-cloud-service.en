---
title: Configure site scripts to allow image updates in the Universal Editor with Coworker
description: Learn how to update your sites scripts to allow content authors to use Coworker within the Universal editor to find and replace images.
---


# Configure site scripts to allow image updates in the Universal Editor with Coworker {#universal-editor-image-update-coworker}

Content authors can use [Coworker](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows) within the Universal Editor [to find and replace an image in a selected component.](/help/sites-cloud/authoring/universal-editor/coworker-image.md) Coworker updates the selected component with the AEM Assets delivery URL.

To use this functionality, the site's client-side scripts must be updated. These changes are required for AEM Assets delivery URLs to render as images on the Edge Delivers Services site.

## Configure the site scripts {#configure}

Edge Delivery Services sites use client-side scripts to control how page content is rendered. Add the following changes to the site's scripts so that AEM Assets delivery URLs are rendered as images, including when Coworker updates an image.

### Render linked images in `scripts/scripts.js` {#render-images}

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

### Handle image updates in `scripts/editor-support.js` {#handle-updates}

Import `decorateLinkedPictures` from `scripts.js`:

```js
import { decorateButtons, decorateMain, decorateLinkedPictures } from './scripts.js';
```

In `applyChanges()`, call `decorateLinkedPictures` on the updated content before decorating it.

- **Block branch:** Call `decorateLinkedPictures(newBlock)` before `decorateButtons(newBlock)`.
- **Section branch:** Call `decorateLinkedPictures(newSection)` before `decorateButtons(newSection)`.
- **Default-content branch:** Call `newElements.forEach((el) => decorateLinkedPictures(el))` before `element.replaceWith(...newElements)`.

### Preserve AEM Assets delivery URLs {#preserve-urls}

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

## Use Coworker to find and replace images {#use-integration}

Now that you have completed the required steps, [content authors can use Coworker in the Universal Editor side panel](/help/sites-cloud/authoring/universal-editor/coworker-image.md) to find and replace an image in a selected component.
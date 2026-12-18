# Photo viewer for Artem Chubaryan Photography

The viewer runs on [GitHub Pages](https://armaxis.github.io/photo-viewer/). Squarespace hosts the photos. The viewer reads their URLs and dimensions from [albums.json](albums.json). Keep the original Squarespace gallery on each page so its images remain hosted and editable.

## Add a new album

1. In Squarespace, create a new project under Photos. Add a native Gallery section and upload your photos there. Arrange them in the desired order, save and publish the page. Note the public URL and its final path segment (the slug).
2. Open the published page in desktop Chrome. Open Developer Tools → Console. The original gallery may be hidden by site CSS after embedding, but its image metadata remains in the page. Run the snippet below. It copies an album JSON object to the clipboard. Change the title in the snippet to the album name. Check the photo count and order. If no photos are found, inspect the gallery markup and collect each image’s data-image and data-image-dimensions attributes manually.

~~~javascript
const seen = new Set();
const photos = [...document.querySelectorAll('.gallery-section-wrapper img')]
  .map(img => {
    const [width, height] = (img.dataset.imageDimensions || '').split('x').map(Number);
    return { src: img.dataset.image, width, height, alt: img.alt || '' };
  })
  .filter(p => p.src && p.width && p.height && !seen.has(p.src) && seen.add(p.src));
const album = {
  slug: location.pathname.split('/').filter(Boolean).pop(),
  title: 'REPLACE WITH ALBUM TITLE',
  source: location.origin + location.pathname,
  photos
};
copy(JSON.stringify(album, null, 2));
~~~

3. In the personal [photo-viewer repository](https://github.com/Armaxis/photo-viewer), open albums.json and choose Edit. Add the copied object inside the top-level array, separated from the preceding object by a comma. Keep the closing bracket. Each slug must be unique. Commit to main. Check the Pages deployment under Actions and wait for it to finish.
4. In the Squarespace project editor, add the saved section named Section 1 from Add Section → Saved. Open its Embed block and choose the code snippet editor. Replace the iframe with the code below, changing SLUG to the exact JSON slug and the title to the album name. Save and publish. Keep the native gallery section in place. The existing Custom CSS hides it on pages with the viewer embed.

~~~html
<iframe title="Album photo carousel" src="https://armaxis.github.io/photo-viewer/?album=SLUG&amp;embed=1&amp;v=2" style="width:100%;height:min(60vw,520px);border:0;" allow="fullscreen" allowfullscreen></iframe>
~~~

5. Open the published page on desktop and phone. Check the first and last photos, image count, swipe, pinch zoom and fullscreen. Check that only the embedded viewer is visible. If the old gallery is also visible, the page’s gallery markup may need a matching Custom CSS selector. If the viewer says the album was not found, check the slug and Pages deployment.

## Update an existing album

Upload or reorder images in the Squarespace gallery, publish, then repeat the extraction and replace that album’s photos array in albums.json. Preserve its slug unless you also update the iframe. Squarespace changes do not automatically sync to GitHub. Photo files remain on Squarespace’s CDN.

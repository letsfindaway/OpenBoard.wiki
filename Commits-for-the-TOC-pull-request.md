The table-of-contents pull request is a major work consisting of 13 commits, adding or changing 2390 lines of code and touching 102 files. This documentation shall describe the work done in the individual commits.

## [refactor: let items know their media assets](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/b90a49c949e7f3dc4ec95fa66b660df6a6fdfafa)

Currently the relative dependencies to the media asset files are not known by the graphics items. Instead the scene has functions to derive that information depending on the item type. This commit moves the knowledge about media asset files to the items themselves, making it much easier to manage media assets.

Media asset items are graphic items, which have one or more backing files. The following is a list of all classes, which are media asset items:

- `UBGraphicsMediaItem` with the derived classes `UBGraphicsAudioItem` and `UBGraphicsVideoItem`
- `UBGraphicsPDFItem`
- `UBGraphicsPixmapItem`
- `UBGraphicsSvgItem`
- `UBGraphicsWidgetItem` with the derived class `UBGraphicsW3CWidgetItem`

We introduce a common base class `UBMediaAssetItem` derived from `UBItem`. This base class defines an interface common to these classes containing a pure virtual function `mediaAssets()`, which must be implemented by all derived classes, and a function `setMediaAssets()`, which can optionally be implemented by a derived class. These functions provide a common way how items know and inform about their media assets.

A small change was necessary in `UBSvgSubsetAdaptor` so that a `UBGraphicsPixmapItem` always knows the underlying image file name.

We removed the function `clearSource()` from `UBItem` and all derived classes. Previously an item could delete the associated media asset files. We now want to reuse the same media asset file for several items. This requires to move the management of these files out of the items.

We changed `UBGraphicsScene::relativeDependencies()` to return a list of strings instead a list of URLs. Previously all invokers of this function converted the result to a string, so it seems to be more natural to already return a string here. This causes small changes in `UBBoardController`, `UBDocumentController` and `UBPersistenceManager`. This function is now also much easier, as we can simply use the `UBMediaAssetItem::mediaAssets()` function instead of the previous `switch` statement which had to distinguish the item types and handle each of them differently. 

An additional function `UBGraphicsScene::mediaAssetItems()` was introduced to return the media asset items of a scene.

## [refactor: single place to copy scenes](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/48d65d32bfc413c800dc980bc49e52a9372d165c)

As already discussed in https://github.com/letsfindaway/OpenBoard/issues/198, OpenBoard has several different implementations for copying a scene, even with slightly different behavior. This commit harmonizes this and introduces one single implementation for copying a page within a document or between documents. In the end this commit deletes much more lines than it adds (123+/296-).

For this we extend `UBDocument::copyPage()` to handle all scene copying and use it everywhere.

When copying a scene, we keep the item UUIDs, as they only need to be unique within the scene. However we exchange the scene UUID. This is especially important when duplicating a scene to distinguish between the original scene and the copy. Note that the TOC uses the scene UUID to identify scenes and relies on their uniqueness.

## [performance: hash map for fast item lookup by uuid](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/1c173c04f53a4b64b833abd05e19b06e0e8be836)

In some cases there is the need to lookup an item on a scene by its UUID. This was implemented in `UBGraphicsScene::itemForUuid()` as a loop over all items of the scene. Here we already had a comment which recommended to replace this by a map lookup. This commit implement this recommendation. The hash map and access function are now part of `UBCoreGraphicsScene`. Al all items are added or removed from a scene using functions of this class, this is the natural place to handle the map.

It is no longer necessary to store the item UUID additionally in a `QGraphicsItem` data attribute, so we removed this. It is also no longer necessary that each item implements its own, mostly identical copy of `setUuid()`. We now have one single implementation in `UBItem`.

Some usages to get the UUID in `UBSvgSubsetAdaptor` and `UBGraphicsScene` had to be adapted.

## [feat: asset based UUID for name of media asset files](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/5588fe657bac38d7a56d6fe0ecc68331365936f8)

This commit implements an important feature to reuse media asset files for several items. The idea is to use SHA-1 based UUIDs for media asset file names. Such a UUID is not random, but derived from the file contents in a deterministic way. It still guarantees that UUIDs for different files are very likely to be different. We added a function `mediaAssetUuid()` to `UBMediaAssetItem` to calculate such UUIDs from arbitrary data.

Using such UUIDs as file name, we can simply compare file names instead of file content to find out whether two files are identical.

It is now very important to separate the item UUID from the media asset UUID. Previously this was very often, but not always the same. This required some changes in `UBSvgSubsetAdaptor`, `UBBoardController` and `UBDocumentController`. When copying a media asset file in the `UBPersistenceManager` it is no longer an error if the target file already exists. This just indicates that some other item is already using the same media asset file and that we can simply reuse this file instead of copying it.

## [cleanup: remove UBForeignObjectsHandler](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/28977a733136847b28bd29c686ac7a246871dfef)

We can now remove the `UBForeignObjectsHandler` as it is no longer used anywhere. We had to remove some `#include` statements and commented code, that's all.

## [drop: CFF support](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/afec4e049e2caae5a9e7cde5eb5de1419428d594)

The next thing we removed was support for the CFF file format. Export support was already disabled, and import support was broken. To avoid adapting such dead code during the following work we decided to remove these classes.

Also the related code in `UBDocumentManager` was removed.

## [feat: add table-of-content (TOC)](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/fc3b326514bba6e72f9ee8b792bd56bf4a416cc4)

Now again a more constructive and probably even the most important commit, adding the basics of a table-of-contents (TOC) to the code. There is a new class `UBToc` holding the data of the table-of-contents and a `UBTocSerializer` for loading and saving the TOC as JSON. An instance of `UBToc` is created and managed by `UBDocument`.

For an in-depth discussion of the TOC see here: [Introducing an updated document format](https://github.com/letsfindaway/OpenBoard/wiki/Introducing-an-updated-document-format). For this commit it is most important to understand, that the page file names like `page000.svg` and the page number are now no longer directly related. Instead we use the TOC to lookup the page file name by page number. 

We now use the following naming:

- The **page index** is the page number minus 1. So the first page has index 0 and so on.
- The **page ID** is the number used in the file name.

Previously both have been identical. Now a lookup in the TOC is necessary to translate a page index to a page ID. See also [here](https://github.com/letsfindaway/OpenBoard/wiki/Introducing-an-updated-document-format#page-index-and-page-id) for a deeper discussion.

For the classes and their APIs this means:

- `UBDocument` functions are always dealing with a **page index**.
- `UBPersistenceManager` functions are always dealing with a `page ID`.

This commit therefore had to touch all places where the `UBPersistenceManager` was called. A corresponding function in the `UBDocument` had to be created which does the translation.

On the other hand we could remove much code from `UBPersistenceManager` which was previously used to rename files when pages have been inserted, deleted or moved. These operations are now simple tasks in the TOC performed by `UBDocument`.

To handle transition from documents without TOC to the new document format we also implemented a scanner in `UBDocument::scan()` which creates a TOC by scanning the document directory and the contained scenes. This scanner is further improved in later commits.

To distinguish documents created or modified by previous versions of OpenBoard we updated the document version from 4.8.0 to 4.9.0. This also causes a warning dialog to be displayed to users of previous OpenBoard versions when they attempt to open a document version 4.9.0.

## [refactor: switch pageCount to UBDocument](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/fe4fbf209721b66343fee929efe2b601ca357371)

Now, when the TOC is in place, there is no need to store the document page count in `UBDocumentProxy` and to increment or decrement it when pages are added or removed. Instead, we can simply ask the TOC for the number of entries.

The `UBDocument` therefore gains importance over `UBDocumentProxy` in some places and we adapted sone function signatures to use this.

So we can now use `UBDocument::pageCount()` instead of `UBDocumentProxy::pageCount()` and we removed the latter.

We also removed `UBPersistenceManager::sceneCount()`, which determined the number of pages by iterating over the files in the document directory. A similar task is now performed by  `UBDocument::scan()` when a document has to be converted.

Using a TOC made it more difficult to delete all scenes of a document when it was no longer used. Previously we just iterated over the file names starting from 0, but now the page ID might not be contiguous. We therefore changed the type of the scene cache container from `QHash` to `QMap` to guarantee that scenes are sorted by document in the cache. We can then easily identify the first and last entry in the cache and delete the affected entries.

## [feat: improve handling of media asset UUIDs](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/8365eda96216a894d1df613433bc7c452b833a57)

This commit improved handling of media asset UUIDs and can be seen as improvement of the commit introducing asset based UUIDs. It includes:

- Keep separate asset UUID for SVG items.
- Rename `mediaAssetUuid()` to `createMediaAssetUuid()` to make clear that this is not an access function.
- Make `setMediaAsset()` pure virtual and implement it in all derived
  classes. No default implementation! Each derived class shall take care to handle this.
- Add `UBMediaAssetItem::uuidFromPath()` to derive UUID from path.
- Add `UBMediaAssetItem::mediaAssetUuid()` to get the asset UUID.
- Allow to switch the renderer for `UBGraphicsPDFItem` when the underlying PDF file is renamed.

## [feat: fully convert document while scanning](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/17b029110773c6d5490bbc126739eb83b4cae09e)

This commit makes document conversion during scanning complete. Asset files are copied when they get a new content based UUID. Unreferenced asset files can now be deleted at the end of the scanning process and when a document is closed.

We could remove some now obsolete functions from the `UBSceneCache` which have been used to shift or move scenes. 

## [feat: renumber pages on export](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/e0976c6b5b7c6681adc4e348edc5cbaf928863e7)

To make document exchange between OpenBoard versions easier we added a function to renumber the page files in ascending order during export so that the document is backward compatible. This is now implemented both for UBZ and UBX exports.

We added a `UBPageMapper` which uses the TOC to convert the page file names to a contiguous sequence. At the same time, an updated TOC is created and also added to the export archive.

## [refactor: use QtConcurrent for UBBackgroundLoader](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/9a46e9a4a27d98f6ca6773f37af95cf5fa305bd0)

This commit refactors `UBBackgroundLoader` to use the `QtConcurrent` framework as preparation for the plan to move document scanning to the background. `QtConcurrent::mapped()` provides the functions implemented in `UBBackgroundLoader` nearly out of the box and is much more flexible. E.g. it can easily use multiple threads, thus improving performance.

## [perf: document scan in background](https://github.com/OpenBoard-org/OpenBoard/pull/1268/commits/5aa3955f9c275d7cb020dcd6afe6be5d99cbe6b5)

This final commit now applies the `UBBackgroundLoader` to document scanning. This needed more work on the scanning process and the `UBBackgroundLoader`.

First of all we found, that it is not necessary to do a full scan when a document is selected in the Document mode. Instead it is sufficient to load the first few bytes of each scene to retrieve the scene UUID. This is necessary to identify a scene and to detect whether a scene file name was changed by a previous version of OpenBoard to update the TOC accordingly. Only with this information we're able to display the scene thumbnails in the correct order. This scan is performed in `UBDocument::scan()`.

In a second phase we scan the scenes for media asset items and the associated media asset files. This requires loading each scene. But this process can be deferred until a document is opened. Even then, it can be performed in background and can be interrupted at any point. This scan is performed in `UBDocument::scanAssets()`.

For the latter we had to extend the `UBBackgroundLoader` to allow throttling even if the results are processed in background. A detailled description of the problem and the chosen solution can be found in [Background loading](https://github.com/letsfindaway/OpenBoard/wiki/Background-loading).

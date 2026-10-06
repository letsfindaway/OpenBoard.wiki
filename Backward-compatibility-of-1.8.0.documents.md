OpenBoard 1.8.0 will contain several features which change or augment the document format. Documents created or edited with OpenBoard 1.8.0 will not always be compatible with previous versions. This page describes the details and possible compatibility issues.

## New features affecting compatibility

The following features of OpenBoard 1.8.0 affect the document format and therefore compatibility with earlier versions.

### Table-of-contents

To speed-up page operations on large documents (inserting, removing and reordering pages), OpenBoard 1.8.0 adds a table-of-contents (TOC) to the documents. See [Introducing an updated document format](https://github.com/letsfindaway/OpenBoard/wiki/Introducing-an-updated-document-format) for details.

### Flexible background patterns

OpenBoard 1.8.0 adds a variety of new background patters. The pattern descriptions are added to the pages of the document. Only lined or checkered backgrounds can be processed by previous versions of OpenBoard. See also [Flexible background patterns](https://github.com/letsfindaway/OpenBoard/wiki/Flexible-background-patterns).

### Editable shapes

OpenBoard 1.8.0 provides a set of editable shapes for lines, rectangle, square, circle, ellipse and freehand or regular polygons. These shapes use extensions to the page SVG format.

## Backward compatibility

What happens if I open a document that was created or edited in OpenBoard 1.8.0 in OpenBoard 1.7.7?

### Table-of-contents

OpenBoard 1.7.7 contains a document converter, which can read and process the TOC created in OpenBoard 1.8.0. It can then save the document in the previous format without TOC. This converter is only available in OpenBoard 1.7.7, not in any earlier versions. See [feat: document converter 1.8.0 to 1.7.x](https://github.com/OpenBoard-org/OpenBoard/pull/1443).

So besides a dialog asking the user if they would like to do this conversion, there is no issue arising from the TOC.

### Flexible background patterns

All backgrounds except for standard lined and checkered backgrounds will not be visible on OpenBoard 1.7.7 or earlier. If you modify a document with a previous version, then the background pattern is also lost if you go back to 1.8.0.

### Editable shapes

The same applies to editable shapes. They will not be visible on OpenBoard 1.7.7 or earlier. If you modify a document with a previous version, then the shapes are also lost if you go back to 1.8.0.

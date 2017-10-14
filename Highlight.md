## `String getBookId()`

Returns Book id, which can be provided to intent to folio reader, if not provided id is used from epub's dc:identifier field in metadata.

for reference, look here: <a href="http://www.idpf.org/epub/30/spec/epub30-publications.html#sec-package-metadata-identifiers">IDPF</a>.

in case identifier is not found in the epub, <a href="https://docs.oracle.com/javase/7/docs/api/java/lang/String.html#hashCode()">hash code</a> of book title is used also if book title is not found then hash code of the book file name is used.

## `String getContent()`

Returns Highlighted text content text content.

## `Date getDate()`

Returns Date time when highlight is created (format:- MMM dd, yyyy | HH:mm).

## `String getType()`

Returns Field defines the color of the highlight.

## `int getPageNumber()`

Returns Page index in the book taken from Epub spine reference.

## `String getPageId()`

Returns href of the page from the Epub spine list.

## `String getRangy()`

Contains highlight meta data in terms of rangy format.

<strong>format </strong>:- start$end$id$class$containerId.

for reference, look here: <a href="https://github.com/timdown/rangy">rangy</a>.

## `String getUUID()`

Unique identifier for a highlight for sync across devices.

for reference, look here: <a href = "https://docs.oracle.com/javase/7/docs/api/java/util/UUID.html#toString()">UUID</a>.
.

## `String getNote()`

Returns Note linked to the highlight (optional)
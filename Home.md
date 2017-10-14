![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android wiki!</strong></h1>

FolioReader-Android is an ePub reader and parser framework written in Java.

### Usage

To use FolioReader, create an object of **FolioReader**.

```java
FolioReader folioReader = new FolioReader(context);

```

Call the function openBook().

#### opening book from assets

```java
folioReader.openBook("file:///android_asset/adventures.epub");
```
#### opening book from raw

```java
folioReader.openBook(R.raw.barrett);
```
## Useful information

* [Custom Configuration](https://github.com/codetoart/FolioReader-Android/wiki/Custom-Configuration)
* [Highlight Event](https://github.com/codetoart/FolioReader-Android/wiki/Highlight-Event)
* [Providing External Highlight](https://github.com/codetoart/FolioReader-Android/wiki/Providing-External-Highlight)

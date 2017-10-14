![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android wiki!</strong></h1>

FolioReader-Android is an ePub reader and parser framework written in Java.

### Usage

To use FolioReader, create an object of **FolioReader**.

```java
FolioReader folioReader = new FolioReader();

```

Call the function openBook().

##### opening book from assets

```java
folioReader.openBook(context, "file:///android_asset/adventures.epub");
```
##### opening book from raw

```java
folioReader.openBook(context, R.raw.barrett);
```

##### Custom configuration
```java
Config config = new Config.ConfigBuilder()
                        .nightmode(true)
                        .fontSize(12)
                        .setShowTts(true)
                        .font(Font.ANDADA)
                        .themeColor(R.color.grey_color)
                        .build();
folioReader.openBook(context, "file:///android_asset/adventures.epub", config);
```
#### Receive Highlight Events

you can get highlight event in your main application when a new highlight is added, removed or modified.
the data in the highlight is received as [Highlight](https://github.com/codetoart/FolioReader-Android/wiki/Highlight) and its respective action as [HighlightAction](https://github.com/codetoart/FolioReader-Android/wiki/Highlight-Action)

```java
folioReader.registerHighlightListener(new OnHighlightListener() {
    @Override
    public void onHighlight(HighLight highlight, HighLight.HighLightAction type) {
        // Do something with the received highlight
    }
);
```
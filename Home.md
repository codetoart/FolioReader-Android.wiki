![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android wiki!</strong></h1>

FolioReader-Android is an ePub reader and parser framework written in Java.

### Usage

To use FolioReader, create object of **FolioReader** .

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

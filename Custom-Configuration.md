You can pass custom configuration to **FolioReader** by creating a configuration builder.

```java
FolioReader folioReader = new FolioReader();
Config config = new Config.ConfigBuilder()
                        .nightmode(true) 
                        .fontSize(12)
                        .setShowTts(true)
                        .font(Font.ANDADA)
                        .themeColor(R.color.grey_color)
                        .build();
folioReader.openBook(context, "file:///android_asset/adventures.epub", config);
```
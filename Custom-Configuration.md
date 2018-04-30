You can pass custom configuration to **FolioReader** by creating a [Configuration](https://github.com/FolioReader/FolioReader-Android/wiki/Configuration) builder.

```java
Config config = new Config.ConfigBuilder()
                        .nightmode(true) 
                        .fontSize(1)
                        .setShowTts(true)
                        .font(Font.ANDADA)
                        .themeColor(R.color.grey_color)
                        .build();

FolioReader folioReader = FolioReader.getInstance(getApplicationContext())
        .openBook("file:///android_asset/adventures.epub", config);
```
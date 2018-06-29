You can pass custom configuration to FolioReader by following - 

```java
Config config = new Config()
        .setAllowedDirection(Config.AllowedDirection.ONLY_VERTICAL)
        .setDirection(Config.Direction.VERTICAL)
        .setFont(Constants.FONT_LORA)
        .setFontSize(2)
        .setNightMode(true)
        .setThemeColor(R.color.app_green)
        .setShowTts(true);

FolioReader folioReader = FolioReader.getInstance(getApplicationContext())
        .setConfig(config, true)
        .openBook("file:///android_asset/TheSilverChair.epub");
```

<hr />

### `setConfig(Config config, boolean overrideConfig)`

Pass your configuration and choose to override it every time or just for first execution.

Parameter:

* config - custom configuration.
* overrideConfig - true will override the config, false will use either this config if it is null in application context or will fetch previously saved one while execution.
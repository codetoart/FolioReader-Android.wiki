### <a name="setAllowedDirection"/> `setAllowedDirection(AllowedDirection allowedDirection)`

Set reading direction mode options for users. This method should be called before [setDirection(Direction)](#setDirection) as it has higher preference.

Parameters:

* `allowedDirection` - reading direction mode options for users. Setting to `VERTICAL_AND_HORIZONTAL` users will have choice to select the reading direction at runtime.

<hr />

### <a name="setDirection"/> `setDirection(Direction direction)`

Set reading direction. This method should be called after [setAllowedDirection(AllowedDirection)](#setAllowedDirection) as it has lower preference.

Parameters: 

* `direction` - reading direction.

<hr />

### `setFont(int font)`

Parameters: 

* `font` - You can choose custom font provided by FolioReader:
    * `Constants.FONT_ANDADA` = 1
    * `Constants.FONT_LATO` = 2
    * `Constants.FONT_LORA` = 3
    * `Constants.FONT_RALEWAY` = 4

<hr />

### `setFontSize(int fontSize)`

 Parameters:
 
 * `fontSize` - You can choose `fontSize` from 0 to 4, 0 being textSizeOne till 4 as textSizeFive.

<hr />

### `setNightMode(boolean nightMode)`

 Parameters:
 
 * `nightMode` - `true` makes night mode on.

<hr />

### `setThemeColor(int themeColor)`

 Parameters:
 
 * `themeColor` - Color resource applied app wide as accent color.

<hr />

### `setShowTts(boolean showTts)`

 Parameters:
 
 * `showTts` - flag to toggle <a href="https://developer.android.com/reference/android/speech/tts/TextToSpeech.html">TextToSpeech</a> feature.

<hr />
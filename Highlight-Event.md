#### Receive Highlight Events

You can get highlight event in your main application when a new highlight is added, removed or modified.
the data in the highlight is received as [Highlight](https://github.com/FolioReader/FolioReader-Android/wiki/Highlight) and its respective action as [HighlightAction](https://github.com/FolioReader/FolioReader-Android/wiki/Highlight-Action)

```java
folioReader.setOnHighlightListener(new OnHighlightListener() {
    @Override
    public void onHighlight(HighLight highlight, HighLight.HighLightAction type) {
        // Do something with the received highlight
    }
);
```

Once done with folioReader object don't forget to call static method `clear()` of `FolioReader` class -

```java
Folioreader.clear();
```
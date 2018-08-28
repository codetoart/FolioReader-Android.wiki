Implement `ReadPositionListener` or create it's anonymous implementation - 

```java
folioReader.setReadPositionListener(new ReadPositionListener() {
    @Override
    public void saveReadPosition(ReadPosition readPosition) {
        
        /*Here you get the ReadPositionImpl object which implements ReadPosition.
        ReadPosition has toJson() method which gives JSON in following format - 
        {
        	bookId : string
        	chapterId : string
        	chapterHref : string
        	chapterIndex : integer
        	usingId : boolean
        	value : string
        }
        You can save this last read position in your local or remote db*/
    }
});
```

See Also - [Clean up code][1]

ReadPosition is broadcasted every time when `FolioPageFragment` goes through `onPause()` which means that can happen at following events - 
* Back button, Home button or Recent App button is clicked.
* Drawer icon is clicked.
* Search menu item is clicked.
* Device rotation.
* App goes in background.

[1]: https://github.com/FolioReader/FolioReader-Android/wiki/Clean-up-code
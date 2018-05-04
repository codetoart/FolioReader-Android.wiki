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

Once done with folioReader object don't forget to call static method `clear()` of `FolioReader` class -

```java
Folioreader.clear();
```

ReadPosition is broadcasted every time when `FolioPageFragment` goes through `onPause()` which means that can happen at following events - 
* Back button, Home button or Recent App button is clicked.
* Close icon is clicked.
* Drawer icon is clicked.
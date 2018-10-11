Construct your implementation of `ReadPosition` or construct default `ReadPositionImpl` by following way from JSON string - 

Let us suppose you have following JSON in `String jsonString` variable - 

```json
{
  "bookId": "_simple_book",
  "chapterHref": "/OEBPS/ch03.xhtml",
  "usingId": false,
  "value": "28"
}
```

You can construct default `ReadPositionImpl` using any of these ways - 

```java
ReadPosition readPosition = ReadPositionImpl.createInstance(jsonString);
```

Or

```java
ReadPosition readPosition = new ReadPositionImpl("_simple_book", "/OEBPS/ch03.xhtml", 
                            false, "28");
```

Then pass it to `setReadPosition()` beforing opening book - 

```java
folioReader.setReadPosition(readPosition);
```

Notes - 

From version 0.5.1 `chapterId` and `chapterIndex` are deprecated
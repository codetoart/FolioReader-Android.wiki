Construct your implementation of `ReadPosition` or construct by following way from JSON string - 

```java
ObjectReader objectReader = ObjectMapperSingleton.getObjectMapper().reader();
ReadPosition readPosition = objectReader.forType(ReadPositionImpl.class)
            .readValue("{\n" +
                "  \"bookId\" : \"_simple_book\",\n" +
                "  \"chapterIndex\" : -1,\n" +
                "  \"chapterHref\" : \"OEBPS/ch10.xhtml\",\n" +
                "  \"usingId\" : false,\n" +
                "  \"value\" : \"28\"\n" +
            "}");
```

Then pass it to `setReadPosition()` beforing opening book - 

```java
folioReader.setReadPosition(readPosition);
```

Notes - 

* `chapterIndex` has preference over `chapterHref`, so if you want to give preference to `chapterHref` then set `chapterIndex` to -1.
* `usingId` is true if span tag has id or else it is false.
* `value` has id of span tag if `usingId` is true or it has index of span tag if `usingId` if false.
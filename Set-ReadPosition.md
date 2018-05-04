Construct your implementation of `ReadPosition` or construct by following way from JSON string - 

```java
ObjectReader objectReader = ObjectMapperSingleton.getObjectMapper().reader();
ReadPosition readPosition = objectReader.forType(ReadPositionImpl.class)
            .readValue("{\n" +
                "  \"bookId\" : \"_simple_book\",\n" +
                "  \"chapterId\" : \"id-idp140724860948704\",\n" +
                "  \"chapterHref\" : null,\n" +
                "  \"chapterIndex\" : -1,\n" +
                "  \"usingId\" : false,\n" +
                "  \"value\" : \"28\"\n" +
            "}");
```

Or

```java
ReadPosition readPosition = new ReadPositionImpl("_simple_book", "id-idp140724860948704", 
                            null, -1, false, "28");
```

Then pass it to `setReadPosition()` beforing opening book - 

```java
folioReader.setReadPosition(readPosition);
```

Notes - 

* Priority for chapter identification is as follows - 
    1. `chapterId`
    2. `chapterHref`
    3. `chapterIndex`
* So suppose if you want to give priority to `chapterHref` then set `chapterId` to null and `chapterIndex` to -1.
* `usingId` is true if span tag has id or else it is false.
* `value` has id of span tag if `usingId` is true or it has index of span tag if `usingId` if false.
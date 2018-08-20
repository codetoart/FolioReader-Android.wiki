![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android Wiki!</strong></h1>

FolioReader-Android is an ePub reader written in Java.

### Gradle

Add following dependency to your app build.gradle:

``` java
compile 'com.folioreader:folioreader:0.4.1'
```

Add maven repository to your top level build.gradle:

```groovy
allprojects {
    repositories {
        maven {
            url "http://dl.bintray.com/mobisystech/maven"
        }
    }
}
```

### Usage

Get singleton object of `FolioReader`:

```java
FolioReader folioReader = FolioReader.get();
```

Call the function `openBook()`:

##### opening book from assets - 

```java
folioReader.openBook("file:///android_asset/TheSilverChair.epub");
```
##### opening book from raw - 

```java
folioReader.openBook(R.raw.adventures);
```

<br />

**Note: From v0.4.1 you don't need to specify permissions and `FolioActivity` tag in AndroidManifest.xml**

<br />
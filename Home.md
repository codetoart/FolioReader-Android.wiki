![FolioReader logo](https://raw.githubusercontent.com/FolioReader/FolioReaderKit/assets/folioreader.png)

 <h1 align="center"> <strong>Welcome to the FolioReader-Android wiki!</strong></h1>

FolioReader-Android is an ePub reader written in Java.

### Gradle
Add following dependency to your app build.gradle
``` java
compile 'com.folioreader:folioreader:0.3.7'
```

Add maven repository to your top level build.gradle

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

First add activity tag for FolioActivity in your AndroidManifest.xml

```xml
<activity
    android:name="com.folioreader.ui.folio.activity.FolioActivity"
    android:configChanges="orientation|screenSize"
    android:theme="@style/AppTheme.NoActionBar"/>
```

To use FolioReader, get singleton object of **FolioReader**.

```java
FolioReader folioReader = FolioReader.getInstance(getApplicationContext());
```

Call the function openBook().

##### opening book from assets

```java
folioReader.openBook("file:///android_asset/adventures.epub");
```
##### opening book from raw

```java
folioReader.openBook(R.raw.barrett);
```
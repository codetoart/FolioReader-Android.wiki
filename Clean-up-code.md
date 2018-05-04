* **`FolioReader.clear();`**

    Nullifies readPosition and listeners. <br/>
This method ideally should be used in `onDestroy()` of `Activity` or `Fragment`. <br/>
Use this method if you want to use `FolioReader` singleton instance again in the application, <br/>
else use `FolioReader.stop()` which destruct the `FolioReader` singleton instance. <br/>

* **`FolioReader.stop();`**

    Destructs the `FolioReader` singleton instance. <br/>
Use this method only if you are sure that you won't need to use <br/>
`FolioReader` singleton instance again in application, else use `FolioReader.clear()`.
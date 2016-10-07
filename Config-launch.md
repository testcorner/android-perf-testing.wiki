##Config.java 說明

於 `/app/src/androidTest/java/com/google/android/perftesting` 目錄下有 Config.java 檔。

Config.java 中主要包含了設定應用程式的 package name 以及開啟應用程式的 Launch Library。

```java

public Config() {
        //Fill up the application's packagename you want to test.
        this.TARGET_PACKAGE_NAME = "your-target-package-name";
    }

```

在 `public Config()` 中，`this.TARGET_PACKAGE_NAME="";`等號右邊是輸入應用程式的 package name。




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

-------------------------------------------------------------------------------------------------------------------

PerfTestTemplate.java 中，` private static final int LAUNCH_TIMEOUT = 5000;` 可以自行設定開啟 app 的時間。

每個 testsuite 裡，都必須在 @ClassRule 中宣告 `public static Config mConfig = new Config();`。

如果在這個 testsuite 中，想測試的 app 與預先設定在 Config.java 的有所不同，可在 @ClassRule 新增 package name
```java
public class PerfTestTemplate {

    private static final int LAUNCH_TIMEOUT = 5000;

    @ClassRule
    public static Config config = new Config(New-Package-Name);
}
``` 

於 @BeforeClass 進行開啟 app 的動作，確保他是第一個開始進行的動作。

```java

 @BeforeClass
    public static void setupClass() {

        config.launch(LAUNCH_TIMEOUT);
    }

```

於 @AfterClass 進行關閉 app 的動作。

```java
 @AfterClass
    public static void teardownClass() throws RemoteException {
        
        config.close(LAUNCH_TIMEOUT);
    }
```



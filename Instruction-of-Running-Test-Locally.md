###Step1. 

 * 請於測試裝置上自行安裝欲測試的手機應用程式。
   
   (於 Google Play 安裝該手機應用程式)

 * 請利用 adb over wifi 方式連結手機。

 * 請確認手機與電腦連結於同一個網域。

 * 將手機連結於電腦後，透過 ` adb devices ` 查詢裝置名稱。

 * 查詢裝置 IP 位址 ` adb -s 裝置名稱 shell ip -f inet addr show wlan0 `。

 * 輸入 `adb -s 裝置名稱 tcpip 5555` 開啟 TCP mode。

       --EX-->: `adb -s V2TGLMB5A1404794 tcpip 5555`

 * 輸入 ` adb connect 裝置 IP 位址 ` 開始與電腦連結。

       --EX-->: `adb connect 192.168.14.99`

 * 完成以上手續後，即可拔除手機 USB 連結。

###Step2. 

 * 輸入指令 `git clone https://github.com/testcorner/android-perf-testing.git` 取得測試專案,

 * 請使用 ` Android SDK Manager ` 下載以下 Packages：
 
     * Android SDK Build-tools 23.0.3

     * Android SDK Platform-tools 24 

     * Android Support Repository

     * SDK Platforms Android 6.0 ( Marshmallow ) API 23

 * 前往 perftesting 資料夾。
   
   路徑：`app/src/androidTest/java/com/google/android/perftesting`。
 
[[images/path.png]]

###Step3.
 
取得欲測試之應用程式之 package name,並且將其填入 `Config.java` 裡

(`app/src/androidTest/java/com/google/android/perftesting/Config.java`)

```java

public Config() {
        //Fill up the application's packagename you want to test.
        this.TARGET_PACKAGE_NAME = "your-target-package-name";
    }

```
的字串中。

[Config launch](https://github.com/testcorner/android-perf-testing/wiki/Config-launch) 說明

###Step4.

於 PerfTestTemplate.java 中

  1. 請先取消註解位於第45行的 ` // @PerfTest ` ----> ` @PerfTest `。
     
     測試只會執行有` @PerfTest `標記的 class。
 
  2. 需要自行宣告欲測試的 test rule ( `PerfTestTemplate.java` 51行處可宣告)
     * 目前可用的 test rules
      ```java
      //測量 response time 單位 millisec
      public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(4000);
      //測量 jank percentage 單位 percentage
      public MeasureGraphicStats mMeasureGraphicStats = new MeasureGraphicStats(13);
      //測量 power consumption 單位 mAh
      public MeasureBatteryStats mMeasureBatteryStats = new MeasureBatteryStats(0.03);

      ``` 

    * 可以設定各個 test rule 的 threshold 
      
      --EX-->:  

      `public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(4000);`

    * 各個 test case 也可以另行設定該test case 適用的 test rule threshold。

    * 新增完 test rule 之後，須於 `public TestRule chain = RuleChain` 下
     輸入 ` .around(新增的test rule) ` 以新增 mMeasureExecutionTime 的 test rule 為例

     ----->: `.around(mMeasureExecutionTime)`

  3. `RuleChain`：排序 test rules，排越下面的 test rule 先測量，結果越精準，越不受其他 test rule 影響。  

 
於
`@Rule`中對所有 **Test method/case** 設置 Response Time、Smoothness 的標準值。
```java
public MeasureGraphicStats mMeasureGraphicStats = new MeasureGraphicStats(Default_config);
public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(Default_config);
```

也可於各別 **Test method/case** 中設置 Response Time、Smoothness 的標準值。
```java
@Test
public void testcase(){
  mMeasureExecutionTime.setThresholdInMillis(Default_config);
  mMeasureGraphicStats.setThreshold(Default_config);

 //complete your test case here
}
```

###Step6.
 
於 `PerfTestTemplate.java` 裡將測試前的執行動作 (Setup) 放在
```java
@BeforeClass 
public static void setupClass(){
  //complete your setup here
}
```
裡，如開啟APP。
(*註 ` @BeforeClass ` 可視為該次 test 總開關的 “開”，打開app)

如欲改變各個 test case 的前置作業 (例如：點擊按鈕進入某個選單)，請在 ` @Before ` 套用該前置作業
這些動作並不會納入測試量測中

```java

@Before
    public void setUp() {
        // do something
    }

```

欲測試的 **Test method/case** 放在 `@Test` 裡,並且於測試範圍前後設置 ` @Rule ` 的起始點與結束點,取得該範圍內的數據。

如果沒有設置結束點 ` end() ` 而有設置起始點，則測試會執行至 ` @After ` 自行結束，測量範圍將從 ` begin() ` 至 ` @After `。

如果沒有設置起始點 ` begin() ` 而有設置結束點，則測試會從 ` @Before ` 執行至結束點 ` end() `，測量範圍將從 ` @Before ` 至 ` end() `。

```java
@Test 
public void testCase(){
  //do something

  // start
  mMeasureGraphicStats.begin();
  mMeasureExecutionTime.begin();

  // Put operations you want to measure during the test execution here.

  // end
  mMeasureGraphicStats.end();
  mMeasureExecutionTime.end();  
}
```

如欲改變各個 test case 的後置作業 (例如：點擊按鈕跳出某個選單)，請在 ` @After ` 套用該後置作業
這些動作並不會納入測試量測中

```java

@After
    public void tearDown() {

    }

```

所有 **Test method/case** 結束後的共同執行動作 (teardownClass) 放在

```java
@AfterClass
public static void teardownClass(){
  //complete your teardown here
}
```

(*註 ` @AfterClass ` 可視為該次 test 總開關的 “關”，關掉app)

###Step7.

於 terminal 輸入 `./gradlew runLocalPerfTests`

測試完成後，數據會顯示於 console output。

## 同時測試多支裝置測試注意事項

1. 於 terminal 輸入 `./gradlew runLocalPerfTests` 時，

如欲針對其中一支裝置進行測試時，請在指令後加上裝置ID

EX: `./gradlew runLocalPerfTests_(手機ID)`
(裝置使用 usb cable 連結時，於 terminal 輸入 `adb devices` 即可知道裝置 ID)

2. 多支裝置進行測試時，切勿使用同型號，款式的裝置進行測試，以免影響測試數據。

3. 多支裝置進行測試後的測試結果將依照手機ID分為不同的兩筆 xml 檔案。

4. 如果連結多隻裝置而不指定特定裝置進行測試的話，會依序進行測試，不會同步進行。

## 在測試中開啟不同的 app 注意事項
perftest template.java中

1. `private static final int LAUNCH_TIMEOUT = 5000;`
    
    可以設定打開 app 的時限，如果超過設定的時間範圍
    
    測試將失敗並終止。

2. `public static Config mConfig = new Config()`
    
    如果在 `Config.java` 中預設的 package name 已經是當前 testsuite 要測試的 app,
    
    那麼`public static Config mConfig = new Config()`不須進行修改。
    
    反之，如果今天欲測試的 app 的 package name 並非與 Config.java 所預先設定的 package name 相同，
    
    那麼`public static Config mConfig = new Config()`，需要於 `new Config(新的package name)`，
    
    填入新的 packge name。

3. 
    ```java
    @BeforeClass
    public static void setupClass() {
        Config.launch(LAUNCH_TIMEOUT);
    }

   ```

   `Config.launch("target packagename",LAUNCH_TIMEOUT)` 我們可於 @BeforeClass 裡修改package name
   
    overwrite 預設的 package name 並測試當前修改的package name。


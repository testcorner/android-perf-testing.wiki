#說明

此專案旨在於沒有 source code 的情況下,可以自動化運用 tcp over wifi 的方式做 App 性能測試,並且收集 CPU、GPU、
Smoothness、response-time 等等訊息,並且整合 CI/CD Service, 將訊息圖表化。

#使用需求

* 需用實機測試,不可使用虛擬機。

* 裝置版本: Android 6.0 以上。

* 限制:**HTC系列** 無法正確執行 Systrace 取得資訊、**Nexus系列** 無法取得 DUMP 權限。

* 此測試僅能使用 UIAutomator Library, 並不支援 Espresso。

* 目前只有支援單支手機測試，不支援多支手機同時測試。

#What's New?

 * 透過 adb over wifi 的方式執行測試。

 * 可以自訂 test case 測量的起點 ` begin() ` 以及終點 ` end() ` 和各個 test rule 的 threshold。

 * 可自行選擇欲測試項目的 rule。

#使用步驟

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

 * 前往該資料夾路徑`app/src/androidTest/java/com/google/android/perftesting`。
 
[[images/path.png]]

###Step3.
 
取得欲測試之應用程式之 package name,並且將其填入 `Config.java` 裡

(`app/src/androidTest/java/com/google/android/perftesting/Config.java`)

```java
public static final String TARGET_PACKAGE_NAME="package name"
```
的字串中。

###Step4.

Sample code of whole performance test

```java

@PerfTest
public class MyPerfTest {
    private static final int LAUNCH_TIMEOUT = 5000;

    private UiDevice mDevice = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());

    public MeasureBatteryStats mMeasureBatteryStats = new MeasureBatteryStats(0.05);
    public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(9000);
    public MeasureGraphicStats mMeasureGraphicStats = new MeasureGraphicStats(20);

    @Rule
    public TestRule chain = RuleChain
            .outerRule(mMeasureGraphicStats)
            .around(mMeasureBatteryStats)
            .around(mMeasureExecutionTime);


    @Before
    public void setUp() {
        // Open the app
        Context context = InstrumentationRegistry.getContext();
        final Intent intent = context.getPackageManager()
                .getLaunchIntentForPackage(Config.TARGET_PACKAGE_NAME);

        // Clear out any previous instances
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
        context.startActivity(intent);

        // Wait for the view to appear
        UiDevice device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());
        device.wait(Until.hasObject(By.pkg(Config.TARGET_PACKAGE_NAME).depth(0)), LAUNCH_TIMEOUT);
    }

    @Test
    public void PowerConsumption() throws InterruptedException {
        // Put operations you want to measure during the test execution here.

        // Initialize UiDevice instance
        mDevice = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());

        mMeasureBatteryStats.setpowerUseThresholdMah(0.01);

        int displayWidth = mDevice.getDisplayWidth();
        int displayHeight = mDevice.getDisplayHeight();
        //scroll view
        for (int i = 0; i <= 7; i++) {
            mDevice.swipe(displayWidth / 2, (int) (displayHeight* .9),
                    displayWidth / 2, (int)(displayHeight* .25), 20);

            Thread.sleep(3000);
        }

        mMeasureBatteryStats.end();
    }

    @Test
    public void ResponseTime() throws InterruptedException {
        // Put operations you want to measure during the test execution here.

        // Initialize UiDevice instance
        mDevice = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());

        mMeasureExecutionTime.begin();

        mDevice.findObject(By.text("類型")).click();
        mDevice.wait(Until.hasObject(By.text("華語")), LAUNCH_TIMEOUT);

        mMeasureExecutionTime.end();
    }


    @Test
    public void Smoothness() throws InterruptedException {
        // Put operations you want to measure during the test execution here.

        // Initialize UiDevice instance
        mDevice = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());

        mMeasureGraphicStats.begin();

        int displayWidth = mDevice.getDisplayWidth();
        int displayHeight = mDevice.getDisplayHeight();
        //scroll view
        for (int i = 0; i <= 4; i++) {
            mDevice.swipe(displayWidth / 2, (int) (displayHeight* .9),
                    displayWidth / 2, (int)(displayHeight* .25), 20);

            //Thread.sleep(2000);
        }

        mMeasureGraphicStats.end();
    }



}

```


於 PerfTestTemplate.java 中

  1. 請先取消註解位於第45行的 ` // @PerfTest ` ----> ` @PerfTest `。
     
     測試只會執行有` @PerfTest `標記的 class。
 
  2. 需要自行宣告欲測試的 test rule ( `PerfTestTemplate.java` 51行處可宣告)
     * 目前可用的 test rules
      ```java
      //測量該應用程式在執行某動作的時間
      public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(4000);
      //測量應用程式的畫面流暢度
      public MeasureGraphicStats mMeasureGraphicStats = new MeasureGraphicStats(13);
      //測量該應用程式在特定時間內耗電量
      public MeasureBatteryStats mMeasureBatteryStats = new MeasureBatteryStats(0.03);

      ``` 
       * 引用 rule 的 sample code

         1. 測量應用程式的畫面流暢度 Janky Frames

            ```java

             @Test
             public void Smoothness() throws InterruptedException {
                 // Put operations you want to measure during the test execution here.

                 // Initialize UiDevice instance
                 mDevice = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());

                 mMeasureGraphicStats.begin();

                 int displayWidth = mDevice.getDisplayWidth();
                 int displayHeight = mDevice.getDisplayHeight();
                 //scroll view
                 for (int i = 0; i <= 4; i++) {
                     mDevice.swipe(displayWidth / 2, (int) (displayHeight* .9),
                             displayWidth / 2, (int)(displayHeight* .25), 20);

                     //Thread.sleep(2000);
                 }

                 mMeasureGraphicStats.end();
             }

            ```

                     

    * 可以設定各個 test rule 的 threshold 
      --EX-->  `public MeasureExecutionTime mMeasureExecutionTime = new MeasureExecutionTime(4000);`

    * 各個 test case 也可以另行設定該test case 適用的 test rule。

    * 新增完 test rule 之後，須於 `public TestRule chain = RuleChain` 下
     輸入 ` .around(新增的test rule) ` 以新增 mMeasureExecutionTime 的 test rule 為例

     -----> `.around(mMeasureExecutionTime)`

  3. `RuleChain`：排序 test rules，排越下面的 test rule 先測量，結果越精準，越不受其他放在上層的 test rule 影響。   

###Step5.
 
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
 
測試數據會呈現於 results.xml 中。

###Step8.

再將此專案 commit push, 以 Fork 的方式建立 Repository 在自己的帳號底下.

###Step9.

#Jenkins Setup

Prerequisites: 請先安裝
  * jUnit plugin

  * Measurement plot plugin

  * Test Results Analyzer Plugin

於 Jenkins 建立一個 "Free-style Software Project" 

  1. 點選 Management Jenkins。 

  1. 點選 Configuration。 

  1. 點選 pubic attributes。
 
  1. 點選環境變數。

  1. 新增 `ANDROID_HOME`。

  1. 路徑 `指向sdk`

  1. `Source Code Management` 點選 `Git`

  2. 輸入 `Repository URL`

  3. 點選 `Add Build Step` ---> `Execute Shell`

  4. 輸入 `./gradlew runLocalPerfTests`

  5. `Post build action` 點選 `Publish jUnit test result report`

  6. `Test report XML` 輸入 `results.xml`

  7. `Additional test report features` 新增 `measurement plots`

  8. Apply 之後 Save

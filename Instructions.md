#說明

此專案旨在於沒有 source code 的情況下,可以自動化做 App 性能測試,並且收集 CPU、GPU、
Smoothness、response-time 等等訊息,並且整合 CI/CD Service, 將訊息圖表化。

#使用需求

* 需用實機測試,不可使用虛擬機。

* 裝置版本: Android 6.0 以上。

* 限制:**HTC系列** 無法正確執行 Systrace 取得資訊、**Nexus系列** 無法取得 DUMP 權限。

* 此測試僅能使用 UIAutomator Library, 並不支援 Espresso。

#使用步驟

###Step1. 

 * 請於測試裝置上自行安裝欲測試的應用程式。

 * 請利用 ` adb over wifi ` 方式連結手機。

 * 透過 ` adb devices ` 查詢裝置名稱。

 * 查詢裝置 IP 位址 ` adb -s 裝置名稱 shell ip -f inet addr show wlan0 `。

 * 輸入 ` adb connect 裝置 IP 位址 ` 開始連結。

###Step2. 

輸入指令 `git clone https://github.com/testcorner/android-perf-testing.git` 取得測試專案,指向資料夾路徑`app/src/androidTest/java/com/google/android/perftesting`。

[[images/path.png]]

###Step3.
 
取得欲測試之應用程式之 package name,並且將其填入 `Config.java` 裡
```java
public static final String TARGET_PACKAGE_NAME="package name"
```
的字串中。

###Step4.
 
於
`@Rule`中對所有 **Test method/case** 設置 Response Time、Smoothness 的標準值。
```java
public EnablePostTestDumpsys mEnablePostTestDumpsys = new EnablePostTestDumpsys(Default_config);
public GetExecutionTime mGetExecutionTime = new GetExecutionTime(Default_config);
```

也可於各別 **Test method/case** 中設置 Response Time、Smoothness 的標準值。
```java
@Test
public void testcase(){
  mGetExecutionTime.setThresholdInMillis(Default_config);
  mEnablePostTestDumpsys.setThreshold(Default_config);

 //complete your test case here
}
```

###Step5.
 
於 `PerfTestTemplate.java` 裡將測試前的執行動作 (Setup) 放在
```java
@BeforeClass 
public static void setupClass(){
  //complete your setup here
}
```
裡，如開啟APP。

欲測試的 **Test method/case** 放在 `@Test` 裡,並且於測試範圍前後設置 `@Rule` 的起始點與結束點,取得該範圍內的數據。
```java
@Test 
public void testCase(){
  //do something

  // start
  mEnablePostTestDumpsys.begin();
  mGetExecutionTime.begin();

  // Put operations you want to measure during the test execution here.

  // end
  mEnablePostTestDumpsys.end();
  mGetExecutionTime.end();  
}
```
所有 **Test method/case** 結束後的共同執行動作 (teardownClass) 放在
```java
@AfterClass
public static void teardownClass(){
  //complete your teardown here
}
```

###Step6.

再將此專案 commit push, 以 Fork 的方式建立 Repository 在自己的帳號底下.

###Step7.

Prerequisites: 請先安裝
  * jUnit plugin

  * Measurement plot plugin

  * Test Results Analyzer Plugin

於 Jenkins 建立一個 "Free-style Software Project" 

1. `#General` 勾選 `GitHub project`

2. `Project url` 填寫該專案 url

3. `Source Code Management` 點選 `Git`

4. 輸入 `Repository URL`

5. 點選 `Pre Build Step` ---> `Execute Shell Script`

6. 輸入 `./gradlew runLocalPerfTests`

7. `Post build action` 點選 `Publish jUnit test result report`

8. `Test report XML` 輸入 `results.xml`

9. `Additional test report features` 新增 `measurement plots`

10. Apply 之後 Save

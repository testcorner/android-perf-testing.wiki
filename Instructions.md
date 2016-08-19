#說明

此專案旨在於沒有source code的情況下,可以自動化做App性能測試,並且收集CPU、GPU、
Smoothness、response-time等等訊息,並且整合CI/CD Service,將訊息圖表化。

#使用需求

* 需用實機測試,不可使用虛擬機。

* 裝置版本:Android 6.0以上。

* 限制:**HTC系列** 無法正確執行Systrace取得資訊、**Nexus系列** 無法取得DUMP權限。

* 此測試僅能使用UIAutomator Library,並不支援Espresso。

#使用步驟

###Step1. 
請於測試裝置上自行安裝欲測試的應用程式。

###Step2. 
輸入指令`git clone https://github.com/testcorner/android-perf-testing.git`取得測試專案,指向資料夾路徑`app/src/androidTest/java/com/google/android/perftesting`。

[![Path.png](https://s3.postimg.org/qo50nwwfn/Path.png)](https://postimg.org/image/ad4wrljxr/)

###Step3. 
取得欲測試之應用程式之package name,並且將其填入`Config.java`裡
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
於`PerfTestTemplate.java`裡將測試前的執行動作(Setup)放在
```java
@BeforeClass 
public static void setupClass(){
  //complete your setup here
}
```
裡，如開啟APP。

欲測試的 **Test method/case** 放在`@Test`裡,並且於測試範圍前後設置`@Rule`的起始點與結束點,取得該範圍內的數據。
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
所有 **Test method/case** 結束後的共同執行動作(teardownClass)放在
```java
@AfterClass
public static void teardownClass(){
  //complete your teardown here
}
```
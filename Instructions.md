#說明

此專案旨在於沒有source code的情況下,可以自動化做App性能測試,並且收集CPU、GPU、
Smoothness、response-time等等訊息,並且整合CI/CD Service,將訊息圖表化。

#使用需求

* 需用實機測試,不可使用虛擬機。

* 裝置版本:Android 6.0以上。

* 限制:HTC系列無法正確執行Systrace取得資訊、Nexus系列無法取得DUMP權限。

* 此測試僅能使用UIAutomator Library,並不支援Espresso。

#使用步驟

###Step1. 
請於測試裝置上自行安裝欲測試的應用程式。

###Step2. 
輸入指令`git clone https://github.com/testcorner/android-perf-testing.git`,取得測試專案,指向資料夾路徑`app/src/androidTest/java/com/google/android/perftesting`。

[![Path.png](https://s3.postimg.org/qo50nwwfn/Path.png)](https://postimg.org/image/ad4wrljxr/)

###Step3. 
取得欲測試之應用程式之package name,並且將其填入『Config.java』裡
```javascript
public static final String TARGET_PACKAGE_NAME=“package name”
```
的字串中。
以KKBOX Android 系統為例:
下此command line: adb shell pm list package | grep kkbox。
得到”com.skysoft.kkbox.android“並且替換”<package name>”。
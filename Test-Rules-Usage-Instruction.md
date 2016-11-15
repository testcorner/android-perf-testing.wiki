##Battery Stats Test Rule

使用情境：欲測試手機應用程式耗電量時使用

引用方式：先宣告 MeasureBatteryStats 的 Rule
         在 test case 內 `mMeasureBatteryStats.begin();` 開始蒐集數據。

注意事項：當手機進行充電時，無法得到 Battery Stats 相關資料。

```java
public class BatterySample {

    @Rule
    public EnableBatteryStats mEnableBatteryStats = new EnableBatteryStats(0.05);

    @Test
    public void actionRepeat() {

       mEnableBatteryStats.begin();

       //put your test case here

       mEnableBatteryStats.end();
   }
}
```
---------------------------------------------------------------

##Execution Time Test Rule

使用情境：欲測試手機應用程式跳轉頁面，執行指令的回饋時間。

引用方法：先宣告 MeasureExecutionTime 的 Rule
         在 test case 內 `mMeasureExecutionTime.begin();` 開始蒐集數據。

```java
public class ExecTimeSample {

    @Rule
    public EnableExecutionTime mEnableExecutionTime = new EnableExecutionTime(3000);
    @Test
    public void turnPage() {

       mEnableExecutionTime.begin();

       //put your test case here

       mEnableExecutionTime.end();
   }
}
```

----------------------------------------------------------------

##Graphic Stats Test Rule

使用情境：欲測試手機應用程式畫面流暢度

引用方法：先宣告 MeasureGraphicStats 的 Rule
         在 test case 內 `mMeasureGraphicStats.begin();` 開始蒐集數據。

```java

public class SmoothnessSample {

    @Rule
    public EnableGraphicStats mEnableGraphicStats = new EnableGraphicStats(10);
    @Test
    public void flingGesture() {

        mEnableGraphicStats.begin();

        //put your test case here

        mEnableGraphicStats.end();
    }
}
```

-----------------------------------------------------------------

##Enable Logcat Dump Rule

使用情境：可以查看該次測試的所有資料(耗電量，畫面滑順度.....)

引用方法：宣告 EnableLogcatDump 的 Rule 即可使用。


```java

public class PerfTestTemplate {

    @Rule
    public EnableLogcatDump mEnableLogcatDump = new EnableLogcatDump();

}

```
-----------------------------------------------------------------

##Repeat Rule

使用情境：設定時間，重複執行同一個 test case

引用方法：宣告 RepeatRule 的 Rule
        在 test case 的 @Test 後加上
        `@Repeat(time = 設定的時間)`
        時間單位為毫秒

注意事項：
       
       1.如果在設定時間內，仍有測試動作還沒完成，測試將繼續，直到該次測試完成為止
         數據也將保留。
         EX:假定我設定50秒，但當時間走完時，最後一次測試執行到一半，會繼續測試直到結束為止。
       
       2.@Before 到 @After 之間將會重複執行。  

```java

public class PerfTestTemplate {

    @Rule
    public RepeatRule mRepeatRule = new RepeatRule();

    @Test
    @Repeat(time=5000)
    public void sample() {

        //put your test case here
    }
}
```

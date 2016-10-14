##工具##
Android Studio
uiautomatorviewer：位于android-sdk-linux/tools

##API Level##
23
![](https://cloud.githubusercontent.com/assets/11782999/19338868/6a4687ce-9152-11e6-9973-3b9113cd93d4.png)

##测试步骤##
* 确保待测应用在手机的home页面(即主页面)  
* 创建用例，用于与目标应用交互  
* 执行测试用例:两种方式，IDE右键运行或在pc命令行

##详细步骤##
*打开uiautomatorviewer，查看目标应用的ui
![](https://cloud.githubusercontent.com/assets/11782999/19340499/c4ae0742-915b-11e6-9eb3-1a6d62d2d8c3.png)
![](https://cloud.githubusercontent.com/assets/11782999/19340500/c59a6c2c-915b-11e6-8003-5a3e6bf68444.png)

*打开Android Studio,创建android项目　　

*打开项目，


adb shell am instrument -w -r -e debug false -e class com.example.junittesting.类名 com.example.junittesting.test/android.test.InstrumentationTestRunner
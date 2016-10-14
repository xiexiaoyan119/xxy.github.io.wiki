##工具##
Android Studio
uiautomatorviewer：位于android-sdk-linux/tools

##API Level##
23
![](https://cloud.githubusercontent.com/assets/11782999/19338868/6a4687ce-9152-11e6-9973-3b9113cd93d4.png)

##测试步骤##
* 确保adb正常，且usb连接手机  
* 确保待测应用在手机的home页面(即主页面)  
* 创建用例，用于与目标应用交互  
* 执行测试用例:两种方式，IDE右键运行或在pc命令行

##详细步骤##
*打开uiautomatorviewer，查看目标应用的ui
![](https://cloud.githubusercontent.com/assets/11782999/19340499/c4ae0742-915b-11e6-9eb3-1a6d62d2d8c3.png)
![](https://cloud.githubusercontent.com/assets/11782999/19340500/c59a6c2c-915b-11e6-8003-5a3e6bf68444.png)

*打开Android Studio,创建android项目　　

*打开项目，配置app的build.gradle文件  
apply plugin: 'com.android.application'

android {
    compileSdkVersion 23
    buildToolsVersion "24.0.0"

    defaultConfig {
        applicationId "com.example.junittesting"
        minSdkVersion 18
        targetSdkVersion 23
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}  
dependencies {  
    compile fileTree(include: ['*.jar'], dir: 'libs')  
    testCompile 'junit:junit:4.10'  
    compile 'com.android.support:appcompat-v7:23.4.0'  
    compile 'com.android.support.test:testing-support-lib:0.1'  
    androidTestCompile 'com.android.support.test.uiautomator:uiautomator-v18:2.1.0'  
}  

![](https://cloud.githubusercontent.com/assets/11782999/19374359/81a8dc86-91fd-11e6-80a8-dd1df1243790.png)

*编写测试用例脚本  
package com.example.junittesting;  
import android.support.test.InstrumentationRegistry;  
import android.support.test.filters.SdkSuppress;  
import android.support.test.runner.AndroidJUnit4;  
import android.support.test.uiautomator.UiDevice;  
import android.support.test.uiautomator.UiObject;  
import android.support.test.uiautomator.UiObjectNotFoundException;  
import android.support.test.uiautomator.UiSelector;  

import org.junit.Before;  
import org.junit.Test;  
import org.junit.runner.RunWith;  

@RunWith(AndroidJUnit4.class)
@SdkSuppress(minSdkVersion = 18)
public class CalculatorInstrumentationTest {
    private UiDevice device;

    @Before
    public void before() {
        device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation());
        device.pressHome();
    }

    @Test
    public void demo() throws UiObjectNotFoundException {
        UiObject Calculator = new UiObject(new UiSelector().description("计算器"));

        Calculator.clickAndWaitForNewWindow();
        //UiObject seven = new UiObject(new UiSelector().resourceId("com.miui.calculator:id/btn_7"));
        UiObject seven = new UiObject(new UiSelector().resourceId("com.android.calculator2:id/digit7"));

        seven.click();
        //UiObject plus = new UiObject(new UiSelector().resourceId("com.miui.calculator:id/btn_plus"));
        UiObject plus = new UiObject(new UiSelector().resourceId("com.android.calculator2:id/plus"));


        plus.click();
        //UiObject one = new UiObject(new UiSelector().resourceId("com.miui.calculator:id/btn_1"));
        UiObject one = new UiObject(new UiSelector().resourceId("com.android.calculator2:id/digit1"));

        one.click();
        //UiObject result = new UiObject(new UiSelector().resourceId("com.miui.calculator:id/btn_plus"));
        UiObject result = new UiObject(new UiSelector().resourceId("com.android.calculator2:id/plus"));
        result.click();
        device.pressBack();
    }
}

*执行测试用例脚本  
鼠标放在当前类页面的空白地方，右键－Run CalculatorInstrumentationTest即可


*运行结果　　
![](https://cloud.githubusercontent.com/assets/11782999/19377261/60feaf96-9217-11e6-8cdb-7d4c84815f0a.png)

*命令行运行  
adb shell am instrument -w -r -e debug false -e class com.example.junittesting.CalculatorInstrumentationTest  com.example.junittesting.test/android.support.test.runner.AndroidJUnitRunner

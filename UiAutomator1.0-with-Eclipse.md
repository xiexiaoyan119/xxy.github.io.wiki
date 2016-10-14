##工具##
eclipse  
uiautomatorviewer：位于android-sdk-linux/tools

##API Level##
23
![](https://cloud.githubusercontent.com/assets/11782999/19338868/6a4687ce-9152-11e6-9973-3b9113cd93d4.png)

##jar包##
android.jar：位于android-sdk-linux/platforms/android-23  
uiautomator.jar：位于android-sdk-linux/platforms/android-23  

##测试步骤##
* 确保adb正常，且usb连接手机  
* 确保待测应用在手机的home页面(即主页面)
* 创建用例，用于与目标应用交互
* 将用例build成jar包，并push至手机
* 执行测试用例

##详细步骤##
*打开uiautomatorviewer，查看目标应用的ui
![](https://cloud.githubusercontent.com/assets/11782999/19340499/c4ae0742-915b-11e6-9eb3-1a6d62d2d8c3.png)
![](https://cloud.githubusercontent.com/assets/11782999/19340500/c59a6c2c-915b-11e6-8003-5a3e6bf68444.png)

*打开eclipse,创建Java项目　　

*右键选中工程，在Properties > Java Build Path中：Add Library > JUnit 添加JUnit3/4  

*右键选中工程，在Properties > Java Build Path中：在Add External JARs，导入android-23/文件夹下的uiautomator.jar，android.jar  

*编写测试用例脚本  
package uiautomator;  

import com.android.uiautomator.core.UiDevice;
import com.android.uiautomator.core.UiObject;
import com.android.uiautomator.core.UiObjectNotFoundException;
import com.android.uiautomator.core.UiSelector;
import com.android.uiautomator.testrunner.UiAutomatorTestCase;

public class Calculator extends UiAutomatorTestCase{

	public void testdemo() throws UiObjectNotFoundException{
		UiDevice device = getUiDevice();
		UiObject app = new UiObject(new UiSelector().description("计算器"));

	    app.clickAndWaitForNewWindow();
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
![](https://cloud.githubusercontent.com/assets/11782999/19340727/f6135c46-915c-11e6-8cac-28d209443b1a.png)  

*命令行，生成build文件  
android-sdk-linux/tools/android create uitest-project -n 工程名 -t 6 -p 工程目录  
具体命令：android-sdk-linux/tools/android create uitest-project -n uiautomator -t 6 -p /workspace/uiautomator  

-t　6是执行android list得到的API Levle对应的id信息  
![](https://cloud.githubusercontent.com/assets/11782999/19341062/7e375982-915e-11e6-94a1-b2e2ccf41e74.png)

执行android create命令生成如下内容：　　
Added file /home/xie/Working/workspace/uiautomator/build.xml　　
local.properties　　
project.properties  

*命令行，执行build.xml  
ant build  
![](https://cloud.githubusercontent.com/assets/11782999/19341202/0c3a3ede-915f-11e6-9822-d38899aaf5d3.png)

*Build的结果，生成项目名.jar  
![](https://cloud.githubusercontent.com/assets/11782999/19341385/ccd6e764-915f-11e6-9ae8-52ae17e5ccb2.png)

*push　Jar到手机/data/local/tmp  
adb shell push 工程名.jar　/data/local/tmp

*执行测试用例脚本  
adb shell　uiautomator runtest 工程名.jar -c 包名.类名　　
具体命令：adb shell　uiautomator runtest uiautomator.jar -c uiautomator.Calculator　　

*运行结果,可多次反复执行  
![](https://cloud.githubusercontent.com/assets/11782999/19344445/c06d053c-916c-11e6-9add-a65fe784364f.png)

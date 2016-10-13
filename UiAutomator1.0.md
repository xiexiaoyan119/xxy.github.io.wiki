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
* 确保待测应用在手机的home页面(即主页面)
* 创建用例，用于与目标应用交互
* 将用例build成jar包，并push至手机
* 执行测试用例

##详细步骤##
*打开uiautomatorviewer，查看目标应用的ui
![](https://cloud.githubusercontent.com/assets/11782999/19340499/c4ae0742-915b-11e6-9eb3-1a6d62d2d8c3.png)
![](https://cloud.githubusercontent.com/assets/11782999/19340500/c59a6c2c-915b-11e6-8003-5a3e6bf68444.png)

*打开eclipse,创建Java项目
*右键选中工程，在Properties > Java Build Path中：Add Library > JUnit 添加JUnit3/4； 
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
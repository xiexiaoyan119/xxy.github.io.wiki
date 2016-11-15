##macbook##
##环境##
安装brew
通过brew安装其他工具:numpy, Carthage

##Xcode##
###基本设置###
##内部##
instruments：内存泄漏, timeprofile, leaks, Allocations
Instruments->uiautomation 
iOS code  
##三方##
KIF  
calabash  
###appium###
mac中如何查看ios的唯一标识，uuid通过itunes或xcode->window->devices
Could not determine iOS SDK version

###WebDriverAgent###
fackbook提供，也是服务端和客户端的概念
1. git clone https://github.com/facebook/WebDriverAgent
执行脚本:
cd WebDriverAgent
./Scripts/bootstrap.sh

2. Xcode打开WebDriverAgent项目，选择真机，build和test
验证：http://localhost:5000/inspector

3. 执行命令：
cd /Users/xx/Documents/libusbmuxd
iproxy 5000 8100 5e696e7d8f5620af0accc5d0b49776af354c88ac

4. 已实现功能
5. 未实现功能
控制按钮双击，查看最近使用app
发送控制命令，或在手机内部执行命令，如应用名://
跨应用
微博的弹出框，取消的时候，检测不到（保存草稿，不保存，取消）
swipe:成员从右向左滑动，不生效

通过appstore注册appid，　有什么用处?  
什么情况下会出现文本文件的行尾增加很多^M，gerrit上面没有显示，vi查看或git diff均能看到  
安装自定义的应用时，需验证应用：
通用->设备管理->验证应用（前提必须有wifi）

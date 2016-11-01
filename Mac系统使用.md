##当前系统##
启动时，Press option，查看默认启动的系统和其他系统的切换（Mac/Windows）

##分区##
启动时，Press Command+R，选择磁盘工具
格式化，删除数据，分区

##安装##
在线安装：启动时，Press Command+R，选择在线安装
U盘启动安装

##常识##
终端：launchpad-其他－终端，拖至快捷启动即可  
u盘，只能读：u盘格式是ntfs格式， mac不识别，需要格式化为NFT32或安装Paragon NTFS for MAC OS X（需要正版）
安全与隐私中，没有任何来源选项：打开终端输入：sudo spctl --master-disable 即可。  
Java安装后路径：
启动目录：/Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home/bin
/System/Library/Java
Mac系统配置.bash_profile
xiedeMacBook-Pro:sdk xiexie$ vi ~/.bash_profile 

export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_111.jdk/Contents/Home
export PATH=$JAVA_HOME/bin:$PATH
export APPIUM_HOME=/Applications/Appium.app/Contents/Resources/node_modules/appium/bin
export PATH=$APPIUM_HOME:$PATH
export ANDROID_HOME=/Users/xiexie/Resource/sdk
export PATH=$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools:$PATH
                                                              

##工具##
IDE:xCode　双击安装
Appium：双击安装
Java:双击安装
配置环境变量至.bash_profile中
//brew：可能因为本机之前存在brew，又重新安装了brew导致，可卸载掉
//brew install wget：失败
//brew install pip:失败，　使用firfox下载get-pip.py解决，使用safari得到的文件，总是报语法错误
//https://bootstrap.pypa.io/get-pip.py  使用其他浏览器都会有类似语法错误信息
//执行pip文件：python get-pip.py
//安装pytest：sudo pip install pytest

弃pip用easy_install：pip下载太慢，而mac自带easy_install，执行命令：
sudo easy_install pytest

安装pyh：从浏览器下载，进入文件夹，执行安装命令 sudo python setup.py install
安装requests：sudo easy_install requests


pytest

##基本操作##
命令行：ctr+a跳到行首，ctr+e跳到行尾
左键：普通按键
右键：ctr+按键
系统不锁屏：系统偏好设置->安全与隐私->通用tab（去除进入睡眠或开始屏幕保护程序选项）
系统不黑屏：系统偏好设置->节能器》把那个三角都拉到最后那个：永不。因为电脑黑屏后，执行在手机中的程序就不运行了
系统不屏保：系统偏好设置->桌面与屏幕保护程序->开始前闲置永不
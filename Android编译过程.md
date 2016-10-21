１、要编译哪些模块？

在Android Studio的Gradle窗口，可但到任务的分类和分级，可双击执行；含默认任务和自定义任务

２、模块在哪里？

cC即connectedCheck这个任务，执行结果在项目名/app/build/reports/androidTests/connected/com.example.junittesting.html


$gradle cC

:app:preBuild UP-TO-DATE

:app:preDebugBuild UP-TO-DATE

:app:checkDebugManifest

:app:preReleaseBuild UP-TO-DATE

。。。。

:app:connectedAndroidTest

:app:connectedCheck

BUILD SUCCESSFUL

Total time: 19.044 secs

This build could be faster, please consider using the Gradle Daemon: http://gradle.org/docs/2.4/userguide/gradle_daemon.html

app:dexDebug

３、动态版本声明，加号的形式

//testCompile 'org.mockito:mockito-core:1.+'

4、多渠道打包  
buildTypes＋Product Flavo  
单个打包命令：  
./gradlew assembleDebug  
./gradlew assemble**BuildTypes** 执行某个特定的任务  

全部打包命令：  
第一种方式：./gradlew assemble默认打包所有渠道的APK包  
第二种方式：通过gradle文件配置(buildTypes+product flavo)  

每新增一种渠道包，打开File->Project Struture->app->BuildTypes即可看各种渠道的配置信息



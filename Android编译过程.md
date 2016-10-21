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
buildTypes打包成几种类型，如debug, release
单个打包命令：  
./gradlew assembleDebug  
./gradlew assemble**BuildTypes** 执行某个特定的任务  

全部打包命令：  
第一种方式：./gradlew assemble默认打包所有渠道的APK包  
第二种方式：通过gradle文件配置(buildTypes+product flavo)  

每新增一种buildtypes，打开File->Project Struture->app->BuildTypes即可看各种types的配置信息

ProductFlavors用于多种渠道包配置，且每种渠道包都会build出所有的buildTypes的包  
如：
buildTypes{
debug{}
release{}
}

productFlavors{
mi{}
appstore{}
}  
执行./gradlew assemble，将得到4个APK包，含midebug, mirelease, appstoredebug, appstorerelease.apk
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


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

5、签名打包
生成自己的keystore：~/jdk1.8.0_65/bin/keytool -genkey -alias youapp.keystore -keyalg RSA  -validity 1000　 -keystore youapp.keystore  
//输入第一个密码即可，最后一个密码回车即可，密码是一样的
//在当前目录下产生youapp.keystore文件，若不加 -keystore，也会产生keystore信息，但看不到文件，通过keytool -list 可以查看；通过keytool -delete -alias youapp.keystore删除。
keytool -list -v -keystore keystoreName -storepass keystorePassword //查看keystore文件的内容

配置：默认使用~/.android/debug.keystore
使用自定义的keystore:将生成的keystore文件mv至项目需要的位置
signingConfigs {
        debug {
            // No debug config
        }
        release {
            storeFile file("keystore文件的路径/youapp.keystore")
            storePassword "123456"//keystore创建时的密码
            keyAlias "youapp.keystore"//keystore创建时的别名
            keyPassword "123456"//keystore创建时的密码
        }
    }  
验证：  
./gradlew clean  
./gradlew assemble  
结果successful即可，且~/项目/app/build/outputs/apk存在**app-Normal-release.apk**和app-Normal-release-unsigned.apk
6、生成签名证书
keytool -certreq -keyalg RSA -alias -file certreq.csr -keystore

7、debug的默认配置？
即使不配置任何信息，debug也会存在两种类型的文件，签名和未签名的  
app-productflavor-debug.apk app-productflavorl-Debug-unsigned.apk


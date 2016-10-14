###常见命令###
gradle -v　打印gradle版本
gradle cC　即connectedCheck，运行所有需要链接设备或模拟器的校验, 并行运行
gradle build
gradle clean
gradle tasks　打印所有的任务
gradle tasks --all　打印所有任务详细内容
gradle lint 检查错误　安卓自身也带有命令：lint --list　lint --show
gradle  aR　assembleRelease

###查看模块依赖###
gradle -q dependencies app:dependencies

------------------------------------------------------------
Root project
------------------------------------------------------------

No configurations

------------------------------------------------------------
Project :app
------------------------------------------------------------

_debugAndroidTestApk - ## Internal use, do not manually configure ##
\--- com.android.support.test.uiautomator:uiautomator-v18:2.1.0

_debugAndroidTestCompile - ## Internal use, do not manually configure ##
\--- com.android.support.test.uiautomator:uiautomator-v18:2.1.0


###查看具体某个依赖###
gradle -q dependencies app:dependencies --configuration androidJacocoAnt
------------------------------------------------------------
Root project
------------------------------------------------------------

No configurations

------------------------------------------------------------
Project :app
------------------------------------------------------------

androidJacocoAnt - The Jacoco ant tasks to use to get execute Gradle tasks.
\--- org.jacoco:org.jacoco.ant:0.7.4.201502262128
     +--- org.jacoco:org.jacoco.core:0.7.4.201502262128
     |    \--- org.ow2.asm:asm-debug-all:5.0.1
     +--- org.jacoco:org.jacoco.report:0.7.4.201502262128
     |    +--- org.jacoco:org.jacoco.core:0.7.4.201502262128 (*)
     |    \--- org.ow2.asm:asm-debug-all:5.0.1
     \--- org.jacoco:org.jacoco.agent:0.7.4.201502262128

(*) - dependencies omitted (listed previously)

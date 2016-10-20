１、clean，清楚了哪些？

gradle clean和菜单build->Clean　Project一致，都是删除build文件夹

２、gradle　sync什么时候需要做？
有更新配置时，同步

３、build.gradle中下载的jar，从下载到哪里？  
~/.gradle/caches/modules-2/files-2.1
一般有3个文件夹，分别放置含*.pom, *.jar, *-source.jar

４、build.gradle下载类的编写规则？  
jcenter()仓库的
https://bintray.com/bintray/jcenter

５、如何删除冲突的类？  

６、避免每次启动都进行网络gradle  
File-Settings-Gradle->Offline work，选择本地目录
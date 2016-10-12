##gradle VS gradlew##
gradlew是gradle的wrapper，只用于项目当前路径下，命令差不多

##gradlew的问题##
前提：gradle已配置在系统path中
问题：每次执行gradlew，都会自动提示下载gradle。。。。

第一种方法：
任其下载，下载完会在~/.gradle/wrapper/dists/gradle-2.4-all/3i2gobhdl0fm2tosnn15g540i0多出

第二种方法：copy一份已存在的gradle-2.4/，gradle-2.4-all.zip.lck，gradle-2.4-all.zip.ok到~/.gradle/wrapper/dists/gradle-2.4-all/3i2gobhdl0fm2tosnn15g540i0路径下，即可
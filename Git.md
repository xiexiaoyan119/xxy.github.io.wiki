##git clone出错##
###场景###
* ssh-keygen 
* 查看主目录下.ssh
* 生成2个文件： id_rsa id_rsa.pub
* copy id_rsa.pub内容添加至gerrit上ssh安全
* 本地PC命令行：git clone。。。。，提示unable to negotiate with legacyhost:no matching key exchange method found. Their offer:diffie-hellman-group1-sha1  

###解决办法###
* vi ~/.ssh/config　没有就新建
* 增加如下信息：
Host gerrit.com.cn(服务器地址)
   KexAlgorithms +diffie-hellman-group1-sha1
* 再重新git clone....即成功clone
* 参考www.openssh..com/legacy.html
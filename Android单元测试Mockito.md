##前提条件：
Android Studio
JDK1.8
Android Project

##下载
mockito-core-2.1.0-RC.1.jar
如果当前项目中没有junit-4.12.jar，也需要增加此项目

##配置在项目中
copy至项目的libs目录，并点击jar包右键－>Add as library
项目的当前build.xml中，会增加２条信息
compile files('libs/junit-4.12.jar')
compile files('libs/mockito-core-2.1.0-RC.1.jar')

同时在build.xml中增加如下编译信息
testCompile 'junit:junit:4.12'
testCompile "org.mockito:mockito-core:1.+"

##样例
 List<Integer> mock = mock( List.class );＃若不强转会报错
 when( mock.get(0)).thenReturn(2);
 System.out.println(mock.get(0));#若没有上一步stub，则输出为null，反之，输出为２
 assert 2== mock.get(0);

##注意事项
1.mock对象需要注意数据类型强制转换
mock的List对象时，注意template，List<Integer> mock = mock( List.class );
否则when( mock.get(0)).thenReturn(2);会报错
报错信息：Gradle: error: incomparable types: int and Object

2.mock对象需经过stub之后才会有数据
mock对象直接调用，默认string类型返回null，int返回0， 布尔返回false
when( mock.get(0)).thenReturn(2);之后可直接调用，输出期望的结果
##单元测试进化
只测public的方法，私有的总会被public调到
单元测试框架：JUnit, TestNG

##Junit
TestRunner
TestSuite：如果不指定TestSuite，会创建一个默认的TestSuite。默认TestSuite会扫描当前内中的所有测试方法，然后运行
TestCase：JUnit3（junit.framework）中，测试用例需要继承TestCase类;JUnit4（org.junit）中，测试用例无需继承TestCase类，只需要使用@Test等注解
TestResult

@Test
@Test(expected = *Exception.class)验证方法将抛出*Exception异常，如果没有抛出的话，则测试失败
@Ignore
@BeforeClass　运行一次，用于初始化数据信息，方法名可以任意，但必须是public static void
@AfterClass，运行一次，方法名可以任意，但必须是public static void
@Before　运行不止一次，方法名可以任意，但必须是public static void
@After　运行不止一次　方法名可以任意，但必须是public static void
@Runwith

一套测试用例：@BeforeClass –> @Before –> @Test –> @After –> @AfterClass
每一个测试方法：@Before –> @Test –> @After
每个方法都是独立的，不能存在依赖关系

Android中加入JUnit，若通过AS创建的项目，默认dependency中带有
testCompile 'junit:junit:4.12'

##mock等框架
Mock测重于对功能的模拟
JAVA常用的mock框架：
1. JMock
2. EasyMock　https://www.tutorialspoint.com/easymock/easymock_environment_setup.htm
下载：
3.3.jar https://sourceforge.net/projects/easymock/?source=typ_redirect
3.2.jar http://mvnrepository.com/artifact/org.easymock/easymock/3.2
成功调用普通的接口，但调用普通的Class，总提示有问题
配置：
解决Ｍock普通的类：
cgib: https://github.com/cglib/cglib/releases
objenesis:http://objenesis.org/download.html
使用：https://www.tutorialspoint.com/easymock/easymock_environment_setup.htm
3. Mockito
4. powermock

Stub测重于对功能的测试重现

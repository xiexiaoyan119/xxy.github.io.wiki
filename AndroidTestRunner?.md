###AS默认###

###InstrumentationTestRunner###
Android studio中不加下述信息在AndroidManifest.xml，也不会报错
<uses-library android:name="android.test.runner" />
<instrumentation android:name="android.test.InstrumentationTestRunner"
        android:targetPackage="com.hm.androidtesting" android:label="Tests for My App" />

###AndroidJUnitRunner###
defaultConfig {
        // ......
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }

dependencies {
    // ......
    androidTestCompile 'com.android.support.test:runner:0.3'
}
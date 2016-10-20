Android studio默认
Android studio中不加下述信息在AndroidManifest.xml，也不会报错
<uses-library android:name="android.test.runner" />
<instrumentation android:name="android.test.InstrumentationTestRunner"
        android:targetPackage="com.hm.androidtesting" android:label="Tests for My App" />

AndroidJUnitRunner
###Adding library

The first thing you have to do, is load this library to your project

With Gradle:
```groovy
compile 'com.byox.drawview:drawview:1.0'
```

With Maven:
```xml
<dependency>
  <groupId>com.byox.drawview</groupId>
  <artifactId>drawview</artifactId>
  <version>1.0</version>
  <type>pom</type>
</dependency>
```

##Adding/requesting permissions
If you need to save the current draw as an image file you need to add storage permissions

```xml
<!-- if you need to find a path or read storage state -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<!-- if you need to save a draw as an image -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/> 
```

Or for versions of Android 5.0 or later, you need to do a permission request. See [Android Requesting Permissions Doc](https://developer.android.com/training/permissions/requesting.html)

This is it for configuring the DrawView library. Next step [Customizing attributes]()

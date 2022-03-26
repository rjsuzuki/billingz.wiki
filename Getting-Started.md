## Gradle dependencies

1. Add [jitpack](https://jitpack.io) to your project-level `build.gradle`:

```
repositories {
     mavenCentral()
     google()
     maven {
         url "https://jitpack.io"
     }
}
```

2. Next, add the library dependency to your module-level `build.gradle` file:

Complete package examples:

`implementation "com.github.rjsuzuki:billingz:v${currentVersion}"`

`api "com.github.rjsuzuki:billingz:v${currentVersion}"`

Google only:

```
api ("com.github.rjsuzuki:billingz:v${currentVersion}") {
    exclude module: "amazon"
}
```
Amazon only:
```
api ("com.github.rjsuzuki:billingz:v${currentVersion}") {
    exclude module: "google"
}
```

## Google Setup

1. Refer to their documentation for detailed instructions.

## Amazon Setup

1. Integrate the required classes to get IAP running. Refer to their documentation for detailed instructions.
2. Add the receiver to your project's app-level Android Manifest:

```
<receiver 
    android:name="com.amazon.device.iap.ResponseReceiver" 
    android:permission="com.amazon.inapp.purchasing.Permission.NOTIFY">
    <intent-filter>
        <action android:name="com.amazon.inapp.purchasing.NOTIFY" />
    </intent-filter>
</receiver>
```
## Initialize the Store

Add to your activity/fragment's `onCreate` lifecycle:

```
val store = BillingzStore.Builder()
              .setOrderUpdater(orderUpdater)
              .setOrderValidator(orderValidator)
              .setAccountId(userId)
              .build(context)
```

### How to add module to your project

1. Clone or download project
2. Open Android Studio > open project you want to install the library into.

Next, choose one of the available methods:

3. File > New > New Module
4. Import .JAR/.AAR Package > click Next
   
or,

3. File > New > Import Module
4. Enter the location of the library module directory then click Finish

continue.

5. Make sure the library is listed at the top of your settings.gradle file,
as shown here for a library named "my-library-module":

`include ':app', ':my-library-module'`

6. Open the app module's build.gradle file and add a new line to the dependencies:

```
dependencies {
    implementation project(":my-library-module")
}
```
7. Sync project with gradle files.

[Android Reference](https://developer.android.com/studio/projects/android-library)
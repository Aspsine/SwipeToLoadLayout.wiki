Step 1. Add the JitPack repository in your build.gradle at the end of repositories:
```
repositories {
    maven { url "https://jitpack.io" }
}
```
Step 2. Add the dependency in the form
```
dependencies {
    compile 'com.github.Aspsine:SwipeToLoadLayout:v1.0.2'
}
```
Assume you created an new Android studio project. Now your project's build.gradle should like this:
```
buildscript {
    repositories {
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:1.5.0'
    }
}

allprojects {
    repositories {
        jcenter()
        maven { url "https://jitpack.io" }
    }
}
```
And your module build.gradle shoud like this:
```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 23
    buildToolsVersion "23.0.1"

    defaultConfig {
        applicationId "com.aspsine.swipetoloadlayout"  //here is your application id, not mine
        minSdkVersion 10
        targetSdkVersion 23
        versionCode 1
        versionName "1.0.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    classpath 'com.github.Aspsine:SwipeToLoadLayout:v1.0.2'
}
```
Step 3. Rebuild project.

We done here!

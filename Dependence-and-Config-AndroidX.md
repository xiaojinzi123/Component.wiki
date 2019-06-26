## Video introduce

- [youtube resource](https://youtu.be/sH1vbjAahkA)
- [bilibili resource](https://www.bilibili.com/video/av54974120)

## Special Instructions

- `App` Module in your project is a shell Module also a business Module
- `App` Module will include other business Modules
- In general, there is a Module it's name like `BaseModule`, every business Module will depend on it

## Dependence

![](https://img.shields.io/github/release/xiaojinzi123/Component.svg?label=LastVersion&color=%233fcd12)

Use latest version instead of  `<version>`  , if latest `Tag` is  `v1.0`, then the version is `1.0` 

In your build.gradle of Project to add follow `maven` address

```groovy
maven { url 'https://jitpack.io' }
```

Add follow dependence to your `BaseModule` or business Module

```groovy
api 'com.github.xiaojinzi123.Component:component-impl:<version>-androidx'
```

Or you can use `rx` version,(work with `RxJava2`)

```groovy
api 'com.github.xiaojinzi123.Component:component-impl-rx:<version>-androidx'
```

**Note:** If you use `rx` version, your must depend on `RxJava2`

## Config every business Module(include `App` Module)

### Config the host name of business Module

the name of business Module is freedom, the module name and host name can be different.

But you must ensure the host name is unique.

```
defaultConfig {
        ......
        javaCompileOptions {
            annotationProcessorOptions {
                // Config the host name
                arguments = ["HOST": "your host name,like 'app' or 'module1'"]
            }
        }
    }
```

### Lifecycle of business Module(optional)

[点我配置,您也可以跳过本步骤](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E7%9A%84%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)

### Add Annotation Processor to every business Module

```groovy
annotationProcessor "com.github.xiaojinzi123.Component:component-compiler:<version>-androidx"
// if use kotlin,please use follow code
// kapt "com.github.xiaojinzi123.Component:component-compiler:<version>-androidx"
```

## `Application` Config in Shell Module(`App`)

```java
// init
Component.init(this, BuildConfig.DEBUG);
// if you use rx version,need this line,otherwise delete this line
RxErrorIgnoreUtil.ignoreError(); 
// 注册其他业务模块,注册的字符串是上面各个业务模块配置在 build.gradle 中的 HOST
// register other business Modules
ModuleManager.getInstance().registerArr("component1","component2",......);
if (BuildConfig.DEBUG) {
  		// `Component` can check your hostAndPath and name of Interceptor is repeat or not
  		// so please add follow code when BuildConfig.DEBUG is true
      ModuleManager.getInstance().check();
}
```

## Confusion config

```
// Don't warning
-dontwarn com.xiaojinzi.component.**
-keep class com.xiaojinzi.component.** {*;}
-keep interface com.xiaojinzi.component.** {*;}
-keep class * implements com.xiaojinzi.component.impl.RouterInterceptor{*;}
-keep class * implements com.xiaojinzi.component.application.IComponentApplication{*;}
-keep class * implements com.xiaojinzi.component.support.Inject{*;}
```
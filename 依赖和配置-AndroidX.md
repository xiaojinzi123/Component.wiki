## 特殊说明

- `app` **模块在项目中既是一个壳工程也是一个业务模块.这点务必注意**
- `App` **会包含其他所有的业务模块**
- **而一般工程中会有一个 "BaseModule" 的基础业务模块,每一个业务模块都会依赖 "BaseModule"**

## 依赖

![](https://img.shields.io/github/release/xiaojinzi123/Component.svg?label=LastVersion&color=%233fcd12)

**下面所有的 `<version>` 请替换成最新的版本号,不包含`v` <br/> 比如上面最新的为 `v1.0`,那么版本号就是 `1.0`** 

在 `(工程)Project` 级别的 build.gradle 中添加 maven 地址：

```
maven { url 'https://jitpack.io' }
```

在基础业务模块 `BaseModule` 或者每一个业务模块中添加依赖：

```java
api 'com.github.xiaojinzi123.Component:component-impl:<version>-androidx'
```
或者 RxJava2的实现
```java
api 'com.github.xiaojinzi123.Component:component-impl-rx:<version>-androidx'
```
**rx版本可以轻易的让你的路由和服务发现功能结合RxJava,引用 rx 库请自行在项目依赖 RxJava2**

## 配置每一个业务组件(包括`app`)

### 配置每一个业务组件的 Host 名称

![image.png](https://i.loli.net/2018/12/06/5c08e291917e4.jpg)
<br/>图中的 `component1` 换成你模块的名字

### 配置每一个模块的 `模块Application`

**每一个业务模块必须创建一个 `XXXApplication` 类,并且实现了 `IComponentApplication` ,否则这个业务模块永远加载不到**

```java
@ModuleAppAnno()
// xxx 替换成你模块的名字
public class XxxApplication implements IComponentApplication {
    @Override
    public void onCreate(@NonNull final Application app) {
        // 你可以做一些当前业务模块的一些初始化
    }

    @Override
    public void onDestory() {
        // 你可以销毁有关当前业务模块的东西
    }
}
```

### 每个业务组件中添加注解驱动器

```java
annotationProcessor "com.github.xiaojinzi123.Component:component-compiler:<version>-androidx"
// 如果是 kotlin 模块请使用如下的代码
// kapt "com.github.xiaojinzi123.Component:component-compiler:<version>-androidx"
```

## 壳工程 `App` 的 `Application` 配置如下

```java
// 初始化
ComponentConfig.init(this, BuildConfig.DEBUG);
// 如果你依赖了 rx 版本,需要配置这句代码,否则删除这句
RxRouter.tryErrorCatch(); 
// 注册其他业务模块,注册的字符串是上面各个业务模块配置在 build.gradle 中的 HOST
ModuleManager.getInstance().registerArr("component1","component2","user","help");
if (BuildConfig.DEBUG) {
      // 框架还带有检查重复的路由和重复的拦截器等功能,在 `debug` 的时候开启它
      ModuleManager.getInstance().check();
}
```

## 混淆配置

```
-dontwarn com.xiaojinzi.component.**
-keep class com.xiaojinzi.component.** {*;}
-keep interface com.xiaojinzi.component.** {*;}
```

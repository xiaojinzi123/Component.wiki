## 依赖

![](https://img.shields.io/github/release/xiaojinzi123/Component.svg?label=LastVersion&color=%233fcd12)

**下面所有的 `<version>` 请替换成最新的版本号,不包含`v` <br/> 比如上面最新的为 `v1.0`,那么版本号就是 `1.0`** 

在主工程的 build.gradle 中添加 maven 地址：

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

## 在壳工程 `App` 初始化

```java
ComponentConfig.init(this,true);
```

如果依赖了 `Rx` 版本的实现,再增加以下的代码 
```java
RxRouter.tryErrorCatch(); 
// 这个可以帮助你在路由拿目标界面数据的时候或者整个路由过程中出现的异常可以被忽略,Rxjava2 的错误默认不处理会崩溃哒！！！
```

**在壳工程 `App` 注册业务模块**

**这些字符串不是随便写的,是每一个业务模块在build.gradle文件中配置的,如何配置下文会说到**

```java
// 这些字符串由于会经常用到,所以一般会在 ModuleBase(基础业务库) 中维护一个常量类,每个地方使用常量的方式使用
ModuleManager.getInstance().registerArr("component1","component2","user","help");
```

```
if (BuildConfig.DEBUG) {
      // 框架还带有检查重复的路由和重复的拦截器等功能,强烈建议在 `debug` 的时候开启它
      ModuleManager.getInstance().check();
}
```

## 每一个业务组件的配置

- 配置 业务组件的 Host 名称

![image.png](https://i.loli.net/2018/12/06/5c08e291917e4.jpg)

- 编写业务组件的 Application,继承 IComponentApplication 接口实现创建和销毁的逻辑
	- 创建一个Application 实现 IComponentApplication接口,并且使用 @ModuleApp() 标记
	- 在创建和销毁方法中注册(反注册)自己的路由表,暴露(不暴露)自己的功能给其他的业务组件


**每一个业务模块必须要有这个XXXApplication类,并且实现了IComponentApplication,否则这个业务模块将不会起任何作用**

```java
@ModuleAppAnno()
public class Component1Application implements IComponentApplication {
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

- 在各个业务组件中添加注解驱动器

```java
annotationProcessor "com.github.xiaojinzi123.Component:component-compiler:<version>-androidx"
```

这个会生成各个业务组件的 Application 管理类、路由表、拦截器表和服务表

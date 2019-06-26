## 前言 

> 欢迎您来访问组件化文档 `Wiki`,在这里你将看到对组件化的一个全面的介绍.如果看完还有不懂的,请 `issue` 我.<br/>这里会给出一个最简单的过程完成整个组件化搭建

## 前期配置

`AndroidX` 请查看 [依赖和配置-AndroidX](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE-AndroidX)
非 `AndroidX` 请查看 [依赖和配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE)

## 标记一个目标界面

进阶配置请查看 [RouterAnno注解](https://github.com/xiaojinzi123/Component/wiki/RouterAnno%E6%B3%A8%E8%A7%A3)

@RouterAnno(
        host = "app",
        path = "info"
)
public class InfoAct extends AppCompatActivity {
// ......
}

## 第一个跳转

更多跳转姿势请查看 [代码跳转](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E4%BD%BF%E7%94%A8%E4%BB%A3%E7%A0%81%E8%B7%B3%E8%BD%AC) 或者 [接口跳转](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F)

```
Router.with(context)
      .host("app")
      .path("info")
      .navigate();
```

## 跳转失败？

- 原因1：你没有按照文档上的说的[配置注解驱动器](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E6%AF%8F%E4%B8%AA%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E4%B8%AD%E6%B7%BB%E5%8A%A0%E6%B3%A8%E8%A7%A3%E9%A9%B1%E5%8A%A8%E5%99%A8)
- 原因2：你没有按照文档上的说的 [App中加载对应的模块](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E5%A3%B3%E5%B7%A5%E7%A8%8B-app-%E7%9A%84-application-%E9%85%8D%E7%BD%AE%E5%A6%82%E4%B8%8B)
- 原因3：你在 [App中加载的模块名称](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E5%A3%B3%E5%B7%A5%E7%A8%8B-app-%E7%9A%84-application-%E9%85%8D%E7%BD%AE%E5%A6%82%E4%B8%8B) 和你在模块的 [build.gradle中的配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E9%85%8D%E7%BD%AE%E6%AF%8F%E4%B8%80%E4%B8%AA%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E7%9A%84-host-%E5%90%8D%E7%A7%B0) 不一样
- 原因4：你发起跳转的 `host` 和 `path` 匹配不上目标的 `host` 和 `path`
- 原因5：你可以在 `Logcat` 中看 `Debug` 级别的日志,查看跳转失败的原因

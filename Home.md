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

- 原因1：你发起跳转的 `host` 和 `path` 匹配不上目标的 `host` 和 `path`
- 原因2：你没有按照文档上的配置,请你再仔细的看一下配置的文档,跳不过去一定是要求你配置你没有做到位

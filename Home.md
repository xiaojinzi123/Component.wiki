欢迎来到 `Component` wiki，右边的导航希望能带给你方便。有任何问题欢迎 `issue`。

## 目录
- 配置
  - [`AndroidX` 配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE-AndroidX)
  - [`非 AndroidX` 配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE)
  - [最简单的 `Hello World`](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%BB%E9%A1%B5)

- 路由
  - [Activity 路由：`@RouterAnno`](https://github.com/xiaojinzi123/Component/wiki/RouterAnno-%E6%B3%A8%E8%A7%A3)
  - [Fragment 路由：`@FragmentAnno`](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-Fragment)
  - [拦截器：`@GlobalInterceptor`、`@Interceptor`](https://github.com/xiaojinzi123/Component/wiki/%E6%8B%A6%E6%88%AA%E5%99%A8)
  - [服务发现：`@ServiceAnno`](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%A8%E6%A8%A1%E5%9D%97%E6%9C%8D%E5%8A%A1%E8%B0%83%E7%94%A8)
  - [业务组件的生命周期：`@ModuleAppAnno`](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E7%9A%84%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F)
  - [所有注解说明](https://github.com/xiaojinzi123/Component/wiki/%E6%89%80%E6%9C%89%E6%B3%A8%E8%A7%A3%E8%AF%B4%E6%98%8E)

- 跳转
  - [发起普通跳转](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E4%BD%BF%E7%94%A8%E4%BB%A3%E7%A0%81%E8%B7%B3%E8%BD%AC)
  - [用`RouterApi`发起跳转（类似 Retrofit）](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F)
  - [用`IntentProxy`发起跳转（针对小部件、通知等）](https://github.com/xiaojinzi123/Component/wiki/ProxyIntent)
  - [跳转到`Fragment`](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-Fragment)
  - [跳转动画](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E5%8A%A8%E7%94%BB)

- [自动注入`属性`和`服务实例`](https://github.com/xiaojinzi123/Component/wiki/%E5%B1%9E%E6%80%A7%E5%92%8C-Service-%E7%9A%84%E6%B3%A8%E5%85%A5)
- [文档生成](https://github.com/xiaojinzi123/Component/wiki/%E6%96%87%E6%A1%A3%E7%94%9F%E6%88%90)


- 为什么你应该使用 `Component`
  - [Component 直击开发中的痛点](https://github.com/xiaojinzi123/Component/wiki/Component-%E7%9B%B4%E5%87%BB%E5%BC%80%E5%8F%91%E4%B8%AD%E7%9A%84%E7%97%9B%E7%82%B9)
  - [Component 和 ARouter 比较](https://github.com/xiaojinzi123/Component/wiki/Component-%E5%92%8C-ARouter-%E6%AF%94%E8%BE%83)
  - [ARouter 迁移指南](https://github.com/xiaojinzi123/Component/wiki/ARouter-%E8%BF%81%E7%A7%BB%E6%8C%87%E5%8D%97)
- 设计文档
  - [基本介绍和架构介绍](https://github.com/xiaojinzi123/Component/wiki/%E5%9F%BA%E6%9C%AC%E4%BB%8B%E7%BB%8D%E5%92%8C%E6%9E%B6%E6%9E%84%E4%BB%8B%E7%BB%8D)
  - [名词解释](https://github.com/xiaojinzi123/Component/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A)
- 最佳实践
  - [单 Activity 多 Fragment](https://github.com/xiaojinzi123/Component/wiki/%E5%8D%95-Activity-%E5%A4%9A-Fragment)
  - [业务组件单独运行](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E5%8D%95%E7%8B%AC%E8%BF%90%E8%A1%8C)
  - [常见问题](https://github.com/xiaojinzi123/Component/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 普通跳转的流程示意图

<img src="https://i.loli.net/2019/12/24/wNe6aL9zfi8VBFS.png" width="600px" />

## 跳转拿 `ActivityResult` 的流程示意图

<img src="https://i.loli.net/2019/12/24/64QLq3OmhBuxSvi.png" width="600px" />

## 路由自动登陆示意图

**这里举例的是自动完成登陆功能, 其实可以完成任何事情, 比如权限申请、定位、根据参数请求服务器判断逻辑等等.**

<img src="https://i.loli.net/2019/12/24/mTAp83dGM9b2Jqi.png" width="600px" />
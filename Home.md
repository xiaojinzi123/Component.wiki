欢迎来到 `Component` wiki，右边的导航希望能带给你方便。有任何问题欢迎 `issue`。

## 目录
- 配置
  - [`AndroidX` 配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE-AndroidX)
  - [`非 AndroidX` 配置](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE)
- [最简单的 `Hello World`](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%BB%E9%A1%B5)
- 注解
  -  [`RouterAnno`](https://github.com/xiaojinzi123/Component/wiki/RouterAnno-%E6%B3%A8%E8%A7%A3)
- [拦截器](https://github.com/xiaojinzi123/Component/wiki/%E6%8B%A6%E6%88%AA%E5%99%A8)
- [服务发现](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%A8%E6%A8%A1%E5%9D%97%E6%9C%8D%E5%8A%A1%E8%B0%83%E7%94%A8)
- 跳转
  - [普通跳转](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E4%BD%BF%E7%94%A8%E4%BB%A3%E7%A0%81%E8%B7%B3%E8%BD%AC)
  - [`RouterApi` 跳转](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F). 
  - [跳转 `Fragment`](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-Fragment)
  - [跳转动画](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E5%8A%A8%E7%94%BB)
- [属性和 `Service` 的注入](https://github.com/xiaojinzi123/Component/wiki/%E5%B1%9E%E6%80%A7%E5%92%8C-Service-%E7%9A%84%E6%B3%A8%E5%85%A5)
- [常见问题](https://github.com/xiaojinzi123/Component/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)

## 普通跳转的流程示意图

<img src="https://i.loli.net/2019/12/24/wNe6aL9zfi8VBFS.png" width="600px" />

## 跳转拿 `ActivityResult` 的流程示意图

<img src="https://i.loli.net/2019/12/24/64QLq3OmhBuxSvi.png" width="600px" />

## 路由自动登陆示意图

**这里举例的是自动完成登陆功能, 其实可以完成任何事情, 比如权限申请、定位、根据参数请求服务器判断逻辑等等.**

<img src="https://i.loli.net/2019/12/24/mTAp83dGM9b2Jqi.png" width="600px" />
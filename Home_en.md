## Foreword

> Welcome to `Component` Wiki, Here you will get more infomation aboat `Component`.
>
> If you have some questions after reading, please commit your issue.
>
> Here will describe how to set up project with least code.

## Config

If you use `Androidx`, please see  [Dependence and Config AndroidX_en](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config-AndroidX_en)
Not `AndroidX` please see [Dependence and Config](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE)

## Use Annotation to mark Activity

进阶配置请查看 [RouterAnno注解](https://github.com/xiaojinzi123/Component/wiki/RouterAnno%E6%B3%A8%E8%A7%A3)

@RouterAnno(
        host = "app",
        path = "info"
)
public class InfoAct extends AppCompatActivity {
// ......
}

## 第一个跳转 First Routering

More usage please see  [Code routering](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E4%BD%BF%E7%94%A8%E4%BB%A3%E7%A0%81%E8%B7%B3%E8%BD%AC) or [Api routering](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F)

```java
Router.with(context)
      .host("app")
      .path("info")
      .navigate();
```

## Routering fail?

- reason1：you forget to add Annotation Processor, please see [配置注解驱动器](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E6%AF%8F%E4%B8%AA%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E4%B8%AD%E6%B7%BB%E5%8A%A0%E6%B3%A8%E8%A7%A3%E9%A9%B1%E5%8A%A8%E5%99%A8)
- reason2：you forget to register other business Modules, please see  [App中加载对应的模块](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E5%A3%B3%E5%B7%A5%E7%A8%8B-app-%E7%9A%84-application-%E9%85%8D%E7%BD%AE%E5%A6%82%E4%B8%8B)
- reason3：the name  you [register in applicaiton](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E5%A3%B3%E5%B7%A5%E7%A8%8B-app-%E7%9A%84-application-%E9%85%8D%E7%BD%AE%E5%A6%82%E4%B8%8B) is different from you [config in `build.gradle`](https://github.com/xiaojinzi123/Component/wiki/%E4%BE%9D%E8%B5%96%E5%92%8C%E9%85%8D%E7%BD%AE#%E9%85%8D%E7%BD%AE%E6%AF%8F%E4%B8%80%E4%B8%AA%E4%B8%9A%E5%8A%A1%E7%BB%84%E4%BB%B6%E7%9A%84-host-%E5%90%8D%E7%A7%B0) of your module
- reason4：the host and path you used is different from target Activity's host and path 
- reason5：you can look for the reason in  `Logcat` , `Component` will output error info at `Debug` level.


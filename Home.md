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

进阶配置请查看 [RouterAnno Annotation](https://github.com/xiaojinzi123/Component/wiki/RouterAnno-Anntation)

@RouterAnno(
        host = "app",
        path = "info"
)
public class InfoAct extends AppCompatActivity {
// ......
}

## First Routering

More usage please see  [Code routering](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E4%BD%BF%E7%94%A8%E4%BB%A3%E7%A0%81%E8%B7%B3%E8%BD%AC) or [Api routering](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F)

```java
Router.with(context)
      .host("app")
      .path("info")
      .navigate();
```

## Routering fail?

- reason1：you forget to add Annotation Processor, please see [config annotation processor](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#config-the-host-name-of-business-module)
- reason2：you forget to register other business Modules, please see  [app register other module](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#application-config-in-shell-moduleapp)
- reason3：the name  you [register in applicaiton](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#application-config-in-shell-moduleapp) is different from you [config in `build.gradle`](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#config-the-host-name-of-business-module) of your module
- reason4：the host and path you used is different from target Activity's host and path 
- reason5：you can look for the reason in  `Logcat` , `Component` will output error info at `Debug` level.
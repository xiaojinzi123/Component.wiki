[中文版](https://github.com/xiaojinzi123/Component/wiki/%E4%B8%BB%E9%A1%B5)

## Foreword

> Welcome to `Component` Wiki, Here you will get more infomation aboat `Component`.
>
> If you have some questions after reading, please commit your issue.
>
> Here will describe how to set up project with least code.

## Config

If you use `Androidx`, please see  [Dependence and Config AndroidX](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config-AndroidX)
Not `AndroidX` please see [Dependence and Config](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config)

## Use Annotation to mark Activity

Advanced Use see [RouterAnno Annotation](https://github.com/xiaojinzi123/Component/wiki/RouterAnno-Anntation)

```
@RouterAnno(
        host = "app", //  host is optional, default host is the value which you config in build.gralde
        path = "info"
)
public class InfoAct extends AppCompatActivity {
// ......
}
```

## First Routering

More usage please see  [code routering](https://github.com/xiaojinzi123/Component/wiki/routering-with-code) or [api routering](https://github.com/xiaojinzi123/Component/wiki/routering-api)

```java
Router.with().hostAndPath("app/info").navigate();
```

## Note!

if you finish current `Activity` after start another `Activity`

**Correct usage**
```
Intent intent = new Intent(this, XXXActivity.class);
startActivity(intent);
finish();
```

**Misuse**
```
Router.with()
      .hostAndpath("user/userCenter")
      .navigate();
finish();
```

**Correct usage**
```
Router.with()
      .hostAndpath("user/userCenter")
      .afterxxxAction(() -> {
            finish();
      })
      .navigate();
finish();
```

## Routering fail?

- reason1：you forget to add Annotation Processor, please see [config annotation processor](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#config-the-host-name-of-business-module)
- reason2：you forget to register other business Modules, please see  [app register other module](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#application-config-in-shell-moduleapp)
- reason3：the name  you [register in applicaiton](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#application-config-in-shell-moduleapp) is different from you [config in `build.gradle`](https://github.com/xiaojinzi123/Component/wiki/Dependence-and-Config#config-the-host-name-of-business-module) of your module
- reason4：the host and path you used is different from target Activity's host and path 
- reason5：you can look for the reason in  `Logcat` , `Component` will output error info at `Debug` level.
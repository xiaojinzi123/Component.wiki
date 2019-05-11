
## RouterAnno

这个注解功能是标记一个可路由的界面或者方法,不懂没关系,直接看下面的范例<br/>
首先看下注解中有什么

```
@RouterAnno(
        host = "component1",
        value = "test",
        interceptors = {Component1Interceptor1.class, Component1Interceptor2.class},
        interceptorNames = "user.login",
        desc = "业务组件1的测试界面"
)
```
- `host` 表示模块,`value`表示`path`,
- `interceptors`和`interceptorNames`表示页面拦截器,详情见[解释](https://github.com/xiaojinzi123/Component/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A#%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8),两者的区别就是一个是填写Class属性,另一种填写的是一个字符串
- `desc` 表示描述,但是目前没用


### 标记在 `Activity` 上

```java
@RouterAnno(
        host = "component1",
        value = "test",
        interceptors = {Component1Interceptor1.class, Component1Interceptor2.class},
        interceptorNames = "user.login",
        desc = "业务组件1的测试界面"
)
public class Component1TestAct extends AppCompatActivity{
// ........
}
```

### 标记在静态方法上,方法允许抛出任何`Exception`

`RouterRequest` 对象中有本次路由所有你所需要的参数值

- 第一种是自定义返回 `Intent` 
```java
public class Component1TestAct extends AppCompatActivity{
      @RouterAnno(
            host = ModuleConfig.Module1.NAME,
            path = ModuleConfig.Module1.TEST_QUERY
      )
      public static Intent createIntent(RouterRequest request) {
            Intent intent = new Intent(request.getRawContext(), Component1TestAct.class);
            return intent;
      }
}
```

- 第二种是自定义跳转
```java
public class Component1TestAct extends AppCompatActivity{
      @RouterAnno(
            host = ModuleConfig.Module1.NAME,
            path = ModuleConfig.Module1.TEST_QUERY
      )
      public static void createIntent(RouterRequest request) {
            Intent intent = new Intent(request.getRawContext(), Component1TestAct.class);
            request.getRawContext().startActivity(intent);
      }
}
```

这里给出一个把系统 `App` 详情页面标记成为一个可路由的目标的代码

```
* 系统 App 详情
*
* @param request
* @return
*/
@RouterAnno(host = ModuleConfig.System.NAME, value = ModuleConfig.System.SYSTEM_APP_DETAIL)
    public static void appDetail(@NonNull RouterRequest request) {
        Activity act = request.getActivity();
        Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
        intent.setData(Uri.parse("package:" + request.getRawContext().getPackageName()));
        if (request.requestCode == null) {
            if (act == null) {
                request.fragment.startActivity(intent);
            }else {
                act.startActivity(intent);
            }
        } else {
            if (act == null) {
                request.fragment.startActivityForResult(intent, request.requestCode);
            }else {
                act.startActivityForResult(intent, request.requestCode);
        }
    }
}
```

### RouterAnno 总结

由于可以自定义 `Intent` 和自定义跳转,那么天然就拥有如下的优势

- 可以囊括所有的第三方界面和系统的界面到路由表中,这样子跳转到系统或者第三方的界面的就可以使用组件化带来的优势,并且可以使用各种拦截器,尤其是页面拦截器([解释](https://github.com/xiaojinzi123/Component/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A#%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8))
- 自定义 `Intent` 和 自定义跳转你都可以拿到 `Intent` 做一些操作,这是一些组件化方案不能够的,<br/>
在使用路由跳转的 `intentConsumer` 方法也可以拿到 `Intent`,不包括自定义跳转,自定义 `Intent` 或者标记到 `Activity` 都可以的





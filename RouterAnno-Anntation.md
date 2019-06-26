## Video resource

- [youtube resource](https://youtu.be/NYfScq6BhDY)
- [bilibili resource](https://www.bilibili.com/video/av55297270/)

## RouterAnno Annotation

Use `@RouterAnno` to mark `Activity` or `static method`. Follow me use it~
First there are some attrs, have a look

```java
@RouterAnno(
        host = "component1",
        path = "test",
        interceptors = {Component1Interceptor1.class, Component1Interceptor2.class},
        interceptorNames = "user.login",
        desc = "Component1 Test"
)
```

- `host` means module name, `path` means the path of `Activity or static mehtod`.
- `interceptors`  and `interceptorNames` means `page interceptor`, more detail see [here](https://github.com/xiaojinzi123/Component/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A#%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8).
- `desc` it is useless at present.

### Mark `Activity`

```java
@RouterAnno(
        host = "component1",
        path = "test",
        interceptors = {Component1Interceptor1.class, Component1Interceptor2.class},
        interceptorNames = "user.login",
        desc = "Component1 Test"
)
public class Component1TestAct extends AppCompatActivity{
// ........
}
```

### Mark static method, allow throw any `Exception`

`RouterRequest` have many values you want to get

method must retrun  `Intent` 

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

You can return an system `Intent`, such as:

```java
* System App detail
*
* @param request
* @return
*/
@RouterAnno(
      host = ModuleConfig.System.NAME, 
      path = ModuleConfig.System.SYSTEM_APP_DETAIL
)
public static Intent appDetail(@NonNull RouterRequest request) {
        Activity act = request.getActivity();
        Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);
        intent.setData(Uri.parse("package:" + request.getRawContext().getPackageName()));
        return intent;
}
}
```

### RouterAnno conclusion

Because of custom `Intent` ,so `Component` is more powerful.

- Support third Lib and `System Activity` , All `Activity` can use [page interceptor](https://github.com/xiaojinzi123/Component/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A#%E9%A1%B5%E9%9D%A2%E6%8B%A6%E6%88%AA%E5%99%A8) , it is very useful.
- Custom `Intent`, so you can get `Intent` to do some thing, it also more useful. Also you can use  `intentConsumer`  method to get  `Intent`.
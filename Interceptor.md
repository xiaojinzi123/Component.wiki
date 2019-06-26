# Local Router Interceptor

A class implement `RouterInterceptor`, then this class is an `Interceptor`, follow code is an sample

```java
public class XxxInterceptor implements RouterInterceptor {
    @Override
    public void intercept(Chain chain) throws Exception {
        chain.proceed(chain.request());
    }
}
```

Be used in code

```java
Router.with(this)
  	.host(xxx)
  	.path(xxx)
  	.interceptor(XxxInterceptor.class,......)
  	.navigate()
```

比如在一个目标界面使用,这种把拦截器在目标界面使用称之为页面拦截器

Be used in `@RouterAnno` Annotation. This interceptor is called `page interceptor`

```java
@RouterAnno(
		host = "app",
  	path = "main",
  	// means all routering jump to XxxActivity will pass follow interceptor
    // you can use multiple interceptor
  	interceptor = [XxxInterceptor.class,......]
)
public XxxActivity extends Activity {
  	// ......
}
```

# Global Router Interceptor

How to use：Global Interceptor need use `@GlobalInterceptorAnno(priority = 4)` annotation to mark Class, this **interceptor will be loaded when module is registered**,**can hook all router request**.

Global Interceptor will be sorted by attr priority. The higher the value, the greater the priority

**Usage scenarios：**  比如您需要对所有的路由做处理、做分析等等

- such as you need to hook all router request
- such as you need to analyze every router request

```java
@GlobalInterceptorAnno(priority = 4)
public class Component1Interceptor2 implements RouterInterceptor {

    public Component1Interceptor2(Application application) {
    }

    @Override
    public void intercept(Chain chain) throws Exception {
        chain.proceed(chain.request());
    }

}
```

# Make an alias of Interceptor

Use `@InterceptorAnno(value="xxx")` annotation to mark your `Interceptor` , then the `Interceptor` have an alias , so  what it can do ?

You can use the name of `Interceptor` anywhere.

Usage scenarios1：A module need use an interceptor, but the interceptor is in `User` module

**Declare an interceptor in User Module**

```java
@InterceptorAnno("user.login")
public class UserLoginInterceptor implements RouterInterceptor {

    public UserLoginInterceptor(Context app) {
    }

    @Override
    public void intercept(final Chain chain) throws Exception {
            // ......do login
    }
}
```

**Use in B Module**

```java
@RouterAnno(
        host = "component1",
        value = "testLogin",
  			// Use this interceptor
        interceptorNames = "user.login"
)
public class Component1TestLoginAct extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.component1_test_login_act);
        getSupportActionBar().setTitle("test login");
    }

}
```

**By this way, we can use other module's intercepter**

Usage scenarios2： A activity need to check parameter befor other activity jump to A activity. How to do this ? 

Declare an interceptor which function is to check parameter, not need to use annotation

```java
public class CheckBeforOrderInterceptor implements RouterInterceptor {

        @Override
        public void intercept(RouterInterceptor.Chain chain) throws Exception {
                // do check
        }
}
```

Use CheckBeforOrderInterceptor

```java
@RouterAnno(
        host = ModuleConfig.Main.NAME,
        value = ModuleConfig.Main.MAIN_ORDER_CONFIRM,
        interceptors = {CheckBeforOrderInterceptor.class}
)
public class OrderConfirmAct extends Activity {
}
```
## Foreword

Service Provider is `interface` + `impl` in fact, `interface` is publuc to other, `impl` is hide

### Define Service Interface

![image.png](https://i.loli.net/2018/12/06/5c08e2bb49281.jpg)

```java
public interface Component1Service {
    Fragment getFragment();
    void xxx();
    int count();
    ......
}
```

### Register service interface to `service container`

#### Not singleton

```java
@ServiceAnno(value = {Component1Service.class},singleTon = false)
public class Component1ServiceImpl implements Component1Service {
    private Context context;
    public Component1ServiceImpl(@NonNull Application app) {
        context = app;
        Toast.makeText(app, "created Component1Service service", Toast.LENGTH_SHORT).show();
    }
    @Override
    public Fragment getFragment() {
        return new Component1Fragment();
    }
}
```

#### Singleton

```java
@ServiceAnno(value = {Component1Service.class},singleTon = true)
public class Component1ServiceImpl implements Component1Service {

    private Context context;

    public Component1ServiceImpl(@NonNull Application app) {
        context = app;
        Toast.makeText(app, "created Component1Service service", Toast.LENGTH_SHORT).show();
    }

    @Override
    public Fragment getFragment() {
        return new Component1Fragment();
    }


}
```

### The use of Service

```java
XXXService service = Service.get(XXXService.class);
// then you can call the method
```

**If you use `rx` version, `RxService` will ignore error default if the service is not found. **

If you design your method return-type are `Observable` 、`Single`、`Flowable`、`Completeable`、`Maybe`,

then `RxService` will ignore the error which happened in `RxJava`

```java
RxService.with(Component1Service.class)
                .flatMap(new Function<Component1Service, SingleSource<String>>() {
                    @Override
                    public SingleSource<String> apply(Component1Service service) throws Exception {
                        return service.testError();
                    }
                })
                .observeOn(AndroidSchedulers.mainThread())
                .subscribeOn(Schedulers.io())
                .subscribe(new Consumer<String>() {
                    @Override
                    public void accept(String s) throws Exception {
                        Toast.makeText(TestServiceAct.this, "complete service call,content is ：" + s, Toast.LENGTH_SHORT).show();
                    }
                }, new Consumer<Throwable>() {
                    @Override
                    public void accept(Throwable throwable) throws Exception {
                        Toast.makeText(TestServiceAct.this, "can ignore error,error info is ：" + Utils.getRealThrowable(throwable), Toast.LENGTH_SHORT).show();
                    }
                });
```
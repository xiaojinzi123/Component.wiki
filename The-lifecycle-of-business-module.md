## business module has lifecycle ？

when you register other business module, business module don't know it is be loaded. So `Component` support business module lifecycle

## How to do ?

Create a class which implement  `IComponentApplication`  interface and use  `@ModuleAppAnno`  to mark

```
@ModuleAppAnno()
public class Component1Application implements IComponentApplication {

    @NonNull
    privat Application mApp;

    @Override
    public void onCreate(@NonNull final Application app) {
        mApp = app;
        // you can init something
    }

    @Override
    public void onDestory() {
        // you can destory something
    }

}
```

The constructor support follow situation.

- xxx() — no argments
- xxx(Context context) — have one argment, `Context` is `Application` in fact
- xxx(Application context) -- have one argment

## Conclusion

1. Class must implement  `IComponentApplication` interface
2. Class must be marked by `@ModuleAppAnno` annotation
3. you can create multiple class
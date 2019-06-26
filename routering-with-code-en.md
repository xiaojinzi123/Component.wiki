## Routering with code

### Basic Lib

#### Use url

```java
Router
                .with(this)
                .host("component1")
                .path("main")
                .url("router://component1/main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .navigate();
```

#### Normal routering

```java
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .navigate();
```

#### routering with some argments

```java
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
								.putString("name", "cxj1")
                .putInt("age", 25)
                .navigate();
```

#### Want get callback

```java
Router.with(this)
               .host("component1")
               .path("main")
               .putString("name", "cxj")
               .putString("pass", "123")
               .navigate(new CallbackAdapter() {
                        @Override
                        public void onSuccess(@NonNull RouterResult result) {
                                // routering successful
                        }

                        @Override
                        public void onError(@NonNull Exception error) {
                                // routering fail
                        }
                });
```

#### Use one method to know success and fail

```java
Router.with(this)
               .host("component1")
               .path("main")
               .putString("name", "cxj")
               .putString("pass", "123")
               .navigate(new CallbackAdapter() {
                        @Override
                        public void onEvent(@Nullable RouterResult routerResult, @Nullable Exception error) {
                        }
                });
```

#### routering like startActivityForResult

you should get `ActivityResult` on onActivityResult method

```java
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456) // requestCode
                .navigate();
```

#### Get `ActivityResult`

```java
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456) // requestCode
                .navigateForResult(new BiCallback.BiCallbackAdapter<ActivityResult>() {
                    @Override
                    public void onSuccess(@NonNull RouterResult result, @NonNull ActivityResult activityResult) {
                        super.onSuccess(result, activityResult);
                        // here is activityResult you want
                    }
                });
```

#### Get `Intent`

```
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456) // requestCode
                .navigateForIntent(new BiCallback.BiCallbackAdapter<Intent>() {
                    @Override
                    public void onSuccess(@NonNull RouterResult result, @NonNull Intent intent) {
                        super.onSuccess(result, intent);
                        // here is intent you want
                    }
                });
```

#### Get `Intent` and match resultCode(Activity.RESULT_OK)

```
Router
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456) // requestCode
                .navigateForIntentAndResultCodeMatch(new BiCallback.BiCallbackAdapter<Intent>() {
                    @Override
                    public void onSuccess(@NonNull RouterResult result, @NonNull Intent intent) {
                        super.onSuccess(result, intent);
                        // here is intent you want
                    }
                },Activity.RESULT_OK);
```

### rx lib(support rxjava2)

#### Get Completable

```
// here will return Completable, you can use with other place
Completable completable = RxRouter.with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .call();
completable.subscribe();
```

`rx` 库只是基于基础包支持了 `RxJava2`,所以上述的方式都能转化成为 `Observable` 的方式,具体看下面的演示吧

#### Get `ActivityResult`

```java
RxRouter
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456)
                .newIntentCall()
                .subscribe(new Consumer<Intent>() {
                    @Override
                    public void accept(Intent intent) throws Exception {
                        // here is intent you want
                    }
                }, new Consumer<Throwable>() {
                    @Override
                    public void accept(Throwable throwable) throws Exception {
                        // here is error
                    }
                });
```

#### Don't want to solve error

The error will be ignore

```java
RxRouter
                .with(this)
                .host("component1")
                .path("main")
                .putString("name", "cxj")
                .putString("pass", "123")
                .requestCode(456)
                .newIntentCall()
                .subscribe(new Consumer<Intent>() {
                    @Override
                    public void accept(Intent intent) throws Exception {
                        // here is intent you want
                    }
                });
```

#### Routering auto cancel when `Activity` or `Fragment` is destoried

```java
Router
                .with(this)
                .host(ModuleConfig.System.NAME)
                .path(ModuleConfig.System.CALL_PHONE)
                .interceptors(DialogShowInterceptor.class)
                .navigate(new CallbackAdapter() {
                    @Override
                    public void onEvent(@Nullable RouterResult result, @Nullable Exception error) {
                        super.onEvent(result, error);
                    }

                    @Override
                    public void onCancel() {
                        super.onCancel();
                    }
                });
				// destory
        finish();
```

```java
RxRouter
                .withFragment(this)
                .host(ModuleConfig.System.NAME)
                .path(ModuleConfig.System.CALL_PHONE)
                .interceptors(DialogShowInterceptor.class)
                .navigate(new CallbackAdapter(){
                    @Override
                    public void onEvent(@Nullable RouterResult result, @Nullable Exception error) {
                        super.onEvent(result, error);
                    }

                    @Override
                    public void onCancel() {
                        super.onCancel();
                    }
                });
				// destory fragment
        getActivity().getSupportFragmentManager().beginTransaction().remove(this).commit();
```

#### The action befor routering and after routering

```java
Router
                .with(this)
                .host(ModuleConfig.System.NAME)
                .path(ModuleConfig.System.CALL_PHONE)
                .onBeforJump(new xiaojinzi.component.support.Action() {
                    @Override
                    public void run() throws Exception {
                        Toast.makeText(mContext, "befor startActivity", Toast.LENGTH_SHORT).show();
                    }
                })
                .onAfterJump(new xiaojinzi.component.support.Action() {
                    @Override
                    public void run() throws Exception {
                        Toast.makeText(mContext, "after startActivity", Toast.LENGTH_SHORT).show();
                    }
                })
                .navigate();
```
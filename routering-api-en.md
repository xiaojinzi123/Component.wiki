## Foreword

> Eveny routering can be describe by Api, it have same function as you use code

### The advantage of Routering Api

- Routering will be controllable
- The parameters  of target `Activity` will be show on the Api, so every one know the meaning of parameter can be more easily.

## How to use

The meaning of every Annotation for Api please see  [路由接口注解说明](https://github.com/xiaojinzi123/Component/wiki/%E6%89%80%E6%9C%89%E6%B3%A8%E8%A7%A3%E8%AF%B4%E6%98%8E#%E8%B7%AF%E7%94%B1%E6%8E%A5%E5%8F%A3%E4%B8%8A%E7%9A%84%E6%B3%A8%E8%A7%A3)

#### Declare an Interface such as 'App'

Such as `Retrofit` , create an interface  `App.class`, and write a method to describe routering

Note: you must use `@RouterApiAnno()` Annotation to mark `App.class` , is is necessary.

```java
@RouterApiAnno()
public interface App {
      // @HostAndPathAnno equal @HostAnno + @PathAnno
      @HostAndPathAnno("user/login")
      void toLoginView(Context context);
}
```

#### StartActivity

```java
// execute startActivity
Router.withApi(App.class).toLoginView(this);
```

## Advanced usage

#### Some built-in parameter and return-type

1. parameter
   - Context
   - Fragment
   - Callback
   - BiCallback<T>
2. return-type
   - NavigationDisposable
   - Call
   - Navigator

The above types  can be realized by  `Component`, **Other parameter you need ues opposite anntation to tell `Component` what the meaning of it**

#### Want to know routering callback ?

```
@RouterApiAnno()
public interface App {
      // just add Callback to parameter list
      @HostAndPathAnno("user/login")
      void toLoginView(Context context,Callback back);
}
```

#### Want cancel this routering ?

```java
@RouterApiAnno()
public interface App {
      // you can let return-type is NavigationDisposable then you can use NavigationDisposable to cancael
      @HostAndPathAnno("user/login")
      NavigationDisposable toLoginView(Context context, Callback back);
}
```

#### Want get  `ActivityResult` ?

```java
@RouterApiAnno()
public interface App {
      // Callback change to BiCallback<ActivityResult>
      // add @NavigateAnno(forResult = true) means for `ActivityResult`
      // don't forget to add @RequestCodeAnno(), it means will generate an available `requestCode` for routering.
      @NavigateAnno(forResult = true)
      @RequestCodeAnno()
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<ActivityResult> back);
}
```

#### Want get  `Intent` ?

```
@RouterApiAnno()
public interface App {
      // Callback change to BiCallback<Intent>
      // add @NavigateAnno(forIntent = true) means for `Intent`
      // don't forget to add @RequestCodeAnno(), it means will generate an available `requestCode` for routering.
      @NavigateAnno(forIntent = true)
      @RequestCodeAnno()
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<Intent> back);
}
```

#### Want get `resultCode` ?

```java
@RouterApiAnno()
public interface App {
      // Callback change to BiCallback<Integer>
      // add @NavigateAnno(forResultCode = true) means for `Integer`
      // don't forget to add @RequestCodeAnno(), it means will generate an available `requestCode` for routering.
      @NavigateAnno(forResultCode = true)
      @RequestCodeAnno()
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<Integer> back);
}
```

#### Want get `Intent` and match `resultCode`  ?

```
@RouterApiAnno()
public interface App {
      // Callback change to BiCallback<Intent>
      // add @NavigateAnno(forIntent = true) means for `Intent`
      // resultCodeMatch means will match resultCode by use `Activity.RESULT_OK`
      // don't forget to add @RequestCodeAnno(), it means will generate an available `requestCode` for routering.
      @NavigateAnno(forIntent = true, resultCodeMatch = Activity.RESULT_OK)
      @RequestCodeAnno()
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<Intent> back);
}
```

#### Only want match `resultCode` ?

```
@RouterApiAnno()
public interface App {
      // Callback change to Callback
      // add @NavigateAnno(resultCodeMatch = Activity.RESULT_OK) means will match resultCode by use `Activity.RESULT_OK`
      // don't forget to add @RequestCodeAnno(), it means will generate an available `requestCode` for routering.
      @NavigateAnno(resultCodeMatch = Activity.RESULT_OK)
      @RequestCodeAnno()
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<Intent> back);
}
```

#### Want use specific `requestCode` ?

```java
@RouterApiAnno()
public interface App {
      // @RequestCodeAnno(123) means will use 123 for routering
      @NavigateAnno(forIntent = true)
      @RequestCodeAnno(123)
      @HostAndPathAnno("user/login")
      void toLoginView(Context context, BiCallback<Intent> back);
}
```

#### Want use `requestCode` by parameter ?

```java
@RouterApiAnno()
public interface App {
      // use @RequestCodeAnno() to mark a parameter which class type is `int` or `Integer`
      @NavigateAnno(forIntent = true)
      @HostAndPathAnno("user/login")
      void toLoginView(
            Context context, 
            @RequestCodeAnno() int requestCode, 
            BiCallback<Intent> back
      );
}
```

#### Want global set host for anroutering-api

```java
@RouterApiAnno()
// use @HostAnno() to mark interface
@HostAnno("user")
public interface App {
      @PathAnno("login")
      void toLoginView(Context context);
}
```

#### Set host for method alone

```java
@RouterApiAnno()
@HostAnno("app")
public interface App {
      // value `user` will be use, value 'app' will be ignore
      @HostAnno("user")
      @PathAnno("login")
      void toLoginView(Context context);
}
```

#### Want execute routering when you want to ?

```java
@RouterApiAnno()
public interface App {
      // let return-type be Call is ok.
      // note that return-type is Call is conflict with @NavigateAnno
      @HostAndPathAnno("user/login")
      Call toLoginView(Context context);
}
```

#### Want use more parameter ?

目前支持的全部参数类型都在下面了

All support parameter type is here at present

```
@PathAnno("test")
void test1(Context context,
               @ParameterAnno("data1") String data1,
               @ParameterAnno("data2") byte data2,
               @ParameterAnno("data3") short data3,
               @ParameterAnno("data4") int data4,
               @ParameterAnno("data5") long data5,
               @ParameterAnno("data6") float data6,
               @ParameterAnno("data7") double data7,
               @ParameterAnno("data8") User data8,
               @ParameterAnno("data9") Parcelable data9,
               @ParameterAnno("data10") Serializable data10,
               @ParameterAnno("data11") CharSequence data11,
               @ParameterAnno("data12") Bundle data12,
               @ParameterAnno("data13") ArrayList<String> stringArrayList,
               @ParameterAnno("data14") ArrayList<Integer> integerArrayList,
               @ParameterAnno("data15") ArrayList<Parcelable> parcelableArrayList,
               @ParameterAnno("data16") ArrayList<CharSequence> charSequenceArrayList,
               @ParameterAnno("data17") byte[] data17,
               @ParameterAnno("data18") char[] data18,
               @ParameterAnno("data19") String[] data19,
               @ParameterAnno("data20") short[] data20,
               @ParameterAnno("data21") int[] data21,
               @ParameterAnno("data22") long[] data22,
               @ParameterAnno("data23") float[] data23,
               @ParameterAnno("data24") double[] data24,
               @ParameterAnno("data25") boolean[] data25,
               @ParameterAnno("data26") Parcelable[] data26,
               @ParameterAnno("data27") CharSequence[] data27,
               Bundle data28
);
```
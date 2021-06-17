## 前言

很高兴, Component 能一直保持活力. 最近博主把 **RouterApi** 支持了协程. 下面就介绍一下如何使用吧

下面的用法是对 [RouterApi 基础用法](https://github.com/xiaojinzi123/Component/wiki/%E8%B7%B3%E8%BD%AC-%E6%8E%A5%E5%8F%A3%E8%B7%AF%E7%94%B1%E7%9A%84%E6%96%B9%E5%BC%8F) 的一个补充. 支持了 Kotlin 的协程. 详情请前往 [Component](https://github.com/xiaojinzi123/Component)

## 具体使用

#### 普通跳转等待跳转结果, 失败抛异常

```kotlin
@HostAndPathAnno("user/detail")
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
)
```

#### 获取 ActivityResult

```Kotlin
@NavigateAnno(forResult = true) // 注意这里要和返回值对应
@HostAndPathAnno("user/detail")
@RequestCodeAnno() // 表示随机使用一个 requestCode
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
): ActivityResult
```

#### 获取 Intent 

```kotlin
@NavigateAnno(forIntent = true) // 注意这里要和返回值对应
@HostAndPathAnno("user/detail")
@RequestCodeAnno() // 表示随机使用一个 requestCode
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
): Intent
```

#### 获取 Intent 的同时, 匹配 resultCode(当 resultCode 匹配才返回 Intent, 否则异常)

```kotlin
@NavigateAnno(forIntent = true, resultCodeMatch = Activity.RESULT_OK)
@HostAndPathAnno("user/detail")
@RequestCodeAnno() // 表示随机使用一个 requestCode
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
): Intent
```

#### 获取 resultCode

```kotlin
@NavigateAnno(forResultCode = true)
@HostAndPathAnno("user/detail")
@RequestCodeAnno() // 表示随机使用一个 requestCode
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
): Int
```

#### 单纯的匹配 resultCode(当 resultCode 匹配即表示成功, 否则异常)

```kotlin
@NavigateAnno(resultCodeMatch = Activity.RESULT_OK)
@HostAndPathAnno("user/detail")
@RequestCodeAnno() // 表示随机使用一个 requestCode
suspend fun go(
  context: Context,
  @ParameterAnno("userId") userId: String
)
```


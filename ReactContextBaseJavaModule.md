## getName
返回此视图管理类的名称。这将在JavaScript端`NativeModules`中引用。
```java
  @Override
  public String getName(){
    return "CustomModule";
  }
```

## getConstants
返回JavaScript可访问的特定常量的映射对象。这些常量是可通过`CustomModule.Your_Constant`直接访问。
```java
  @Override
  public Map<String, Object> getConstants() {
    final Map<String, Object> constants = new HashMap<>();
    constants.put("APPID", APPID);
    constants.put("Your_Constant", CONSTANT);

    return constants;
  }
```

## getCurrentActivity
获取此上下文当前附加到的活动，如果未附加则获取{@code null}。
不要保存对此方法返回的对象的长期引用，因为这将导致内存泄漏。
例如，不要将此方法返回的值存储在成员变量中。相反，每当您真正需要活动并调用时，请确保检查{@code null}。

## getReactApplicationContext
子类可以使用此方法访问作为构造函数传递的catalyst上下文

## hasConstants
HasConstant is almost always true for most packages. It can be true by default is you don't know whereas you package as or not some constants.

## initialize
在{@link CatalystApplicationFragment＃createCatalystInstance（）}的结尾处调用此方法，创建CatalystInstance之后，初始化需要的NativeModule CatalystInstance或JS模块。

## canOverrideExistingModule
[https://blog.bam.tech/developer-news/how-to-speed-up-the-opening-of-your-application-react-native-on-android-using-turbo-modules](https://blog.bam.tech/developer-news/how-to-speed-up-the-opening-of-your-application-react-native-on-android-using-turbo-modules)
如果要重写已注册的其他本机模块（例如作为部分注册的），则返回true


## onCatalystInstanceDestroy
module释放资源，在{CatalystInstance#onHostDestroy}之前调用
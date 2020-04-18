![react-native-bridge](https://luokun.oss-cn-hangzhou.aliyuncs.com/github/react-native-limitations-best-practices-to-deal-with-them.png)
> react-native 高级拓展开发文档！

## 简介
 - [文档简介](/React-Sextant/react-native-bridge-docs/wiki/文档简介)

## Android源码目录
#### com.facebook.react.*
 - uimanager
   - [SimpleViewManager.java](/React-Sextant/react-native-bridge-docs/wiki/SimpleViewManager)
   - [ViewGroupManager.java](/React-Sextant/react-native-bridge-docs/wiki/ViewGroupManager)
 - bridge
   - [ReactContext.java](/React-Sextant/react-native-bridge-docs/wiki/ReactContext)
   - [ReactContextBaseJavaModule.java](/React-Sextant/react-native-bridge-docs/wiki/ReactContextBaseJavaModule)
 - [ReactActivity.java](/React-Sextant/react-native-bridge-docs/wiki/ReactActivity)
 - [ReactActivityDelegate.java](/React-Sextant/react-native-bridge-docs/wiki/ReactActivityDelegate)
 
## 踩坑实录

 1. [FileProvider在React Native中的执行时机](https://github.com/React-Sextant/react-native-bridge-docs/issues/1)

# WuKongIMiOSSDK

## 说明

本项目是[悟空IM](https://github.com/WuKongIM/WuKongIM)官方全功能 iOS SDK（Objective-C，支持本地 SQLite 持久化、会话列表、未读数与离线同步）。若需要轻量级 Swift 异步与 AI 流式回复能力，请使用 [WuKongEasySDK-iOS](https://github.com/WuKongIM/WuKongEasySDK-iOS)。

- 官方文档：[中文快速开始](https://docs.githubim.com/zh/sdk/ios/quickstart) · [English Quickstart](https://docs.githubim.com/en/sdk/ios/quickstart)

## 安装（CocoaPods）

```ruby
pod 'WuKongIMSDK', '1.1.1'
```

## 运行

进入到项目Example目录内，执行 `pod install`，然后打开 `Example/WuKongIMSDK.xcworkspace` 运行即可。



## 效果

![](./docs/screen11.png)
![](./docs/screen22.png)
![](./docs/screen33.png)


## 编译SDK


构建模拟器文件

xcodebuild BITCODE_GENERATION_MODE=bitcode OTHER_CFLAGS="-fembed-bitcode" -project '_Pods.xcodeproj' -target 'WuKongIMSDK' -sdk iphonesimulator


// 生成真机文件

xcodebuild BITCODE_GENERATION_MODE=bitcode OTHER_CFLAGS="-fembed-bitcode" -project '_Pods.xcodeproj' -target 'WuKongIMSDK' -sdk iphoneos

// 合并模拟器和真机

lipo -create ./Example/build/Release-iphonesimulator/WuKongIMSDK/WuKongIMSDK.framework/WuKongIMSDK  ./Example/build/Release-iphoneos/WuKongIMSDK/WuKongIMSDK.framework/WuKongIMSDK  -output WuKongIMSDKLib
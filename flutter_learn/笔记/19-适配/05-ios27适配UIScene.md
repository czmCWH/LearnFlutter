#  AppDelegate 生命周期迁移至 UISceneDelegate

Apple 要求使用 iOS 27 SDK（Xcode 27）构建的 UIKit 应用必须采用 UIScene 生命周期，否则启动 App 即被系统终止：

https://docs.flutter.dev/release/breaking-changes/uiscenedelegate
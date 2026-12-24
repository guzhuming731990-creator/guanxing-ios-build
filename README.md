# 观星 GuanXing · iOS 未签名 IPA 构建流水线

本仓库只放构建配置，不改上游代码。流水线会：

1. `git clone` 上游 [`waiwaicai/GuanXing`](https://github.com/waiwaicai/GuanXing)
2. 用 XcodeGen 生成 `GuanXing.xcodeproj`
3. `xcodebuild` 以 `CODE_SIGNING_ALLOWED=NO` 编译 Release arm64
4. 打包成 `Payload/GuanXing.app` 的未签名 IPA，作为构建产物发布

构建入口：Codemagic（工作流 `guanxing-unsigned`）。产物未签名，需用 SideStore / AltStore 自签安装。

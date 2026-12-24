# GitHub Actions IPA 构建流程 — 设计文档

日期：2026-12-24
状态：已确认（对话中确认）

## 意图

用户在 Windows 上无法本地编译 Erosion（Xcode 工程，需要 macOS 的 xcodebuild 和 iOS SDK）。目标：通过 GitHub Actions 在云端 macOS runner 上自动构建出 `Erosion.ipa`，用户从 artifact 下载。

## 背景事实

- 项目是 SwiftUI + Objective-C 的 Xcode 工程；唯一构建入口是 `ipabuild.sh`（xcodebuild 免签构建 + `ldid -S` 写 entitlements + 打包 zip 成 IPA）。
- 代码使用了 iOS 26 的 Liquid Glass API（`.glassEffect`，见 `Erosion/App/UI/Interactions/ButtonStyles.swift` 等），编译需要 iOS 26+ SDK。
- 部署目标 18.0；构建不需要签名证书（`CODE_SIGNING_ALLOWED=NO`）。
- 上游 release 通过 tag（如 `1.1`，见 `latest.json`）分发。

## 目标 / 非目标

**目标**
- 手动触发（workflow_dispatch）+ push 到 main 自动构建
- IPA 作为 workflow artifact 供下载
- 打 tag 时额外发布 GitHub Release 并附 IPA

**非目标**
- 不做真机签名/证书配置（仍由 TrollStore/AltStore/Sideloadly 等侧载）
- 不改动现有构建脚本与源码

## 已考虑的方案

1. **GitHub Actions macOS runner（选定）**：免费（public 仓库）、零证书要求、复用现成脚本。
2. Theos on WSL：编不动 SwiftUI Xcode 工程，放弃。
3. 租用云端 Mac：有成本，方案 1 已够用，放弃。

## 决策记录

- Runner：`runs-on: xcode-27`（GA 镜像，默认 Xcode 27.1，含 iOS 27.x SDK，可编译 `.glassEffect`）。备选 `macos-26`（Xcode 26.6 / iOS 26.5 SDK），若 27 SDK 编译报错则一行改回。
- 依赖：`brew install ldid`（runner 不预装 ldid）。
- 触发：`workflow_dispatch` + `push` 到 main + tag push（`v*` 或数字 tag）。
- Release：tag push 时用 GITHUB_TOKEN 创建 Release 并附 IPA，workflow 内声明 `permissions: contents: write`。

## 留给实施者的

- workflow 文件路径：`.github/workflows/build.yml`
- 构建命令：`./ipabuild.sh`（脚本自身 `set -e`，失败即 fail）
- artifact 命名含构建对应的 SHA，便于区分多次构建
- 验证方式：本地无法跑 macOS runner；以 YAML 语法检查 + 逻辑核对为准，真实验证靠用户 push 后的首次 Actions 运行

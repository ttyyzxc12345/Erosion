# GitHub Actions IPA 构建流程 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 添加一个 GitHub Actions workflow，在云端 macOS runner 上用仓库现成的 `ipabuild.sh` 构建 `Erosion.ipa` 并上传为 artifact（tag 时附到 Release）。

**Architecture:** 单文件 workflow：checkout → brew 装 ldid → 跑 `./ipabuild.sh` → 上传 IPA。免签构建（脚本内置 `CODE_SIGNING_ALLOWED=NO` + ldid），无需任何 secret。

**Tech Stack:** GitHub Actions、`xcode-27` runner 镜像（Xcode 27.1 默认，含 iOS 27 SDK）、Homebrew（ldid）。

**Spec:** `docs/superpowers/specs/2026-12-24-github-actions-ipa-build-design.md`

## Global Constraints

- Runner 标签：`xcode-27`（代码用了 iOS 26 Liquid Glass API `.glassEffect`，需 iOS 26+ SDK；若编译报错可改回 `macos-26`）
- 触发分支：`[main, master, Erosion]`——本仓库当前分支名是 `Erosion`，用户 fork 后默认分支可能是 main/master
- 构建入口固定为 `./ipabuild.sh`（不改动脚本本身）
- workflow 需 `permissions: contents: write`（仅 Release 步骤需要）
- 不新增任何 secret / 证书

## Review Focus

- YAML 语法错误 → Actions 页显示 parse error，workflow 完全不跑。验证：YAML 解析步骤（Task 1 Step 2）。
- 触发分支名对不上（仓库分支是 `Erosion`，不是 main）→ 永远不触发。验证：branches 列表含三个名字（Task 1 Step 1 内容）。
- ldid 未装 → 构建在 entitlements 步骤失败。验证：`brew install ldid` 在构建步骤之前（Task 1 Step 1 内容）。
- Xcode 太旧编不过 `.glassEffect` → 编译报错。验证：`runs-on: xcode-27`（Task 1 Step 1 内容）。
- fork 后 Actions 默认关闭 → push 后无任何 run。这不是文件问题，写入交付说明（Task 1 Step 4）。

---

### Task 1: 创建 build workflow

**Files:**
- Create: `.github/workflows/build.yml`

**Interfaces:**
- Consumes: 仓库根目录的 `ipabuild.sh`（自身 `set -e`，产出根目录 `Erosion.ipa`）
- Produces: workflow 名 `Build IPA`；artifact 名 `Erosion-<full-sha>`；tag push 时 Release 名 = tag 名

- [ ] **Step 1: 写入 `.github/workflows/build.yml`，内容如下（规格固定，逐字使用）**

```yaml
name: Build IPA

on:
  workflow_dispatch:
  push:
    branches: [main, master, Erosion]
    tags: ['*']

permissions:
  contents: write

jobs:
  build:
    runs-on: xcode-27
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install ldid
        run: brew install ldid

      - name: Build IPA
        run: ./ipabuild.sh

      - name: Upload IPA artifact
        uses: actions/upload-artifact@v4
        with:
          name: Erosion-${{ github.sha }}
          path: Erosion.ipa
          if-no-files-found: error

      - name: Attach IPA to release
        if: startsWith(github.ref, 'refs/tags/')
        run: gh release create "$GITHUB_REF_NAME" Erosion.ipa --generate-notes
        env:
          GH_TOKEN: ${{ github.token }}
```

- [ ] **Step 2: 校验 YAML 可解析**

Run: `python -c "import yaml; yaml.safe_load(open('.github/workflows/build.yml', encoding='utf-8')); print('YAML OK')"`
Expected: 输出 `YAML OK`（若本机无 python/PyYAML，改用任何可用 YAML 解析器；解析器都没有则人工逐行核对缩进并在交付说明中注明）

- [ ] **Step 3: 提交**

```bash
git add .github/workflows/build.yml docs/superpowers/specs/2026-12-24-github-actions-ipa-build-design.md docs/superpowers/plans/2026-12-24-github-actions-ipa-build.md
git commit -m "ci: add GitHub Actions workflow to build Erosion.ipa"
```

- [ ] **Step 4: 交付说明（告知用户，不产生文件变更）**

用户侧启用步骤：
1. origin 现指向 `jailbreakdotparty/Erosion`（无推送权限）；需 fork 或自建 public 仓库，把 remote 指过去再 push。
2. fork 的仓库 Actions 默认关闭，去仓库 Actions 标签页点 `I understand my workflows, go ahead and enable them`。
3. 手动触发：Actions → Build IPA → Run workflow；产物在该次 run 页面 Artifacts 下载。
4. 打任意 tag 推送会额外创建 Release 并附 IPA。

# Moledao Bulk Helper

一个给 `https://intern.moledao.io/` 用的 Tampermonkey 用户脚本。

当前脚本文件：
- `moledao-bulk-helper.user.js`

## 功能

- 批量领取 `已通过` 且 `奖励待领` 的 XP
- 半自动处理 `CUBER 待铸造` 任务
- 记住铸造队列，页面刷新后继续
- 铸造成功后自动返回任务列表并打开下一个任务

## 当前铸造流程

之所以做成半自动，是因为平台里的 `铸造 Cuber` 按钮对合成点击不稳定。脚本自动点击后，链上上下文有概率异常，导致 MetaMask 确认后失败。

现在的稳定流程是：

1. 点击 `开始批量铸造`
2. 脚本自动进入下一个 `CUBER 待铸造` 任务
3. 脚本高亮 `铸造 Cuber` 按钮并提示
4. 用户手动点击 `铸造 Cuber`
5. 用户在 MetaMask 手动确认
6. 铸造成功后，脚本自动返回任务列表并继续下一个任务

## 使用方式

1. 安装 Tampermonkey
2. 打开 Raw 安装链接：<https://raw.githubusercontent.com/Hhaizhr/moledao-bulk-helper-userscript/main/moledao-bulk-helper.user.js>
3. Tampermonkey 弹出安装页后点击安装
4. 刷新 `https://intern.moledao.io/`

如果用复制粘贴方式安装，需要确认脚本顶部保留了 `// ==UserScript==` 到 `// ==/UserScript==` 这一整段元信息。否则 Tampermonkey 可能无法把脚本匹配到 Moledao 页面。

页面右下角会出现控制面板，包含两个主要功能：

- `批量领 XP`
- `开始批量铸造`

另有：

- `停止`：清空当前铸造队列并停止流程

## 已验证行为

- `批量领 XP` 已可正常使用
- 半自动铸造流程已可正常使用

## 版本说明

- `v0.5.0`
  - 删除 `展开全部` 按钮
  - 固化为稳定的半自动铸造流程
  - 不再自动滚动或自动点击 `铸造 Cuber`
  - 保留成功后自动回列表并继续下一个任务
- `v0.5.1`
  - 扩大脚本匹配范围到 `*.moledao.io`
  - 补充 Raw 安装链接，避免 GitHub 页面安装方式导致脚本不运行
- `v0.5.2`
  - 修复部分电脑铸造成功返回列表后，队列仍指向刚完成任务并提示找不到任务卡片的问题
  - 如果队列里的任务已经不在 `CUBER 待铸造` 列表中，会自动跳过并继续下一个
- `v0.5.3`
  - 增加面板折叠/展开按钮
  - 折叠状态会自动记住，减少不用时的页面占用

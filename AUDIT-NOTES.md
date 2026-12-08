# 备份备注

> 本文件由备份流程添加，仅记录来源、用途与当前审计状态，不代表安全审计结论。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/Saffsanity/sill |
| 备份仓库 | https://github.com/cenjinqing/jscode_beifen_sill |
| 关系 | fork，默认分支 main |
| 许可证 | Apache-2.0 |
| 星标 | 5,366（2026-12-09 查询） |
| 仓库体积 | 约 24.2 MB |

## 审计状态

**尚未进行后门 / 恶意代码审查**，当前仅为原样备份。使用前建议先做一次静态审查，重点看依赖、外发域名、启动钩子与遥测上报。

## 用途与要点

- 把 Mac 上任意窗口实时投到 iPhone/iPad，支持触控、Apple Pencil、触控板与键盘。
- iOS 客户端配合 Mac 端使用，走局域网或 Tailscale

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork** 拉取上游更新；本地同步：

```bash
git remote add upstream https://github.com/Saffsanity/sill.git
git fetch upstream && git merge upstream/main
```

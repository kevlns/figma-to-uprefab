<!-- Copyright © 2026 Vant <sl_kevln@163.com> -->

# Vant Figma 预制体开发规范

## 定位

本文件仅指导维护 figma-to-uprefab 仓库。运行时技能正本为 skills/figma/SKILL.md；命令机器契约为 v-cli.plugin.json。

## 调用流程

修改前读取相关源文件与 package.json 中的检查命令，保留已有工作区改动。

## 调用规范

技能正文与 references 独立维护。修改命令时同步机器清单及使用说明。独立 CLI 的用户配置默认在 `~/.config/figma-to-uprefab/config.json`，可通过 `FIGMA_TO_UPREFAB_CONFIG` 指定；Unity 工程内的安装回执保存在 `Library/figma-to-uprefab/`。外部宿主显式适配。

## 结果验证

运行 package.json 中与改动相关的检查；区分单测、真实后端、界面和安装验证。不得将模拟结果报告为真实生图或发布成功。

## 参考资料

[使用说明](README.md) · [运行技能](skills/figma/SKILL.md)

## 许可与版权

LGPLv3（含 Vant 应用开发例外）。Copyright © 2026 Vant <sl_kevln@163.com>。

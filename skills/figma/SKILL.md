---
name: figma
description: "将 Figma 标记画板导出为源数据和图片，通过 Unity 转换器生成 UGUI 预制体。"
---
<!-- Copyright © 2026 Vant <sl_kevln@163.com> -->


# Figma 预制体

用 `export` 将标记画板和图片导出到暂存目录，`contract --allow-missing-ir` 检查源清单。已配置转换器的工程用 `build` 生成 IR 和 UGUI 预制体，再用 `contract` 核对产物。配置新工程或检查转换器时分别用 `setup` 和 `unity status`。

在 Vant 会话的 shell 中，示例里的 `v-cli` 代表插件入口：PowerShell 写作 `node "$env:DSH_VANT_CLI"`，sh 写作 `node "$DSH_VANT_CLI"`。 后接 `figma` 和对应参数。完整参数与交付条件见[操作与边界](references/project.md)。

Windows 可指定 Unity.exe，macOS 可指定 Unity.app 或 Contents/MacOS/Unity。使用自定义 Hub 安装根目录时在 macOS 设置 UNITY_EDITORS_ROOT。构建前检查编辑器占用和项目版本，退出后核对生成报告。

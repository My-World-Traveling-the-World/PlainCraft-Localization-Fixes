<div align="center">

# PlainCraft Localization Fixes

**进度、物品标签与 Atmospheric Fauna 语言键补丁（Minecraft 1.21.1 · Fabric）**

![Minecraft 1.21.1](https://img.shields.io/badge/Minecraft-1.21.1-62B47A?style=flat-square)
![Fabric Loader](https://img.shields.io/badge/Loader-Fabric-DBD0B4?style=flat-square)
![Environment Client](https://img.shields.io/badge/Environment-Client-5B9BD5?style=flat-square)
![Java 21+](https://img.shields.io/badge/Java-21%2B-ED8B00?style=flat-square)
![License ARR](https://img.shields.io/badge/License-ARR-lightgrey?style=flat-square)

</div>

## 解决的问题

补充整合包内部分模组缺失的进度标题与描述、通用物品/标签与提示文本（tooltip），同时为 **Atmospheric Fauna** 补充完整的简体中文与繁体中文配置菜单本地化，替换早期的 `plaincraft_atmospheric_fauna_l10n` 独立补丁。

## 目标模组与运行端

| 项 | 值 |
| --- | --- |
| 模组 ID | `plaincraft-localization-fixes` |
| 当前版本 | `0.2.0-local` |
| 目标范围 | `atmospheric-fauna`（可选建议）及整合包内缺失进度、物品与标签译文的模组 |
| 运行端（`environment`） | `client`（仅客户端） |
| 许可证 | `ARR`（见 `fabric.mod.json`） |

## 实现机制

纯语言资源包式 Fabric Mod（不包含任何 Java 类与 Mixin），通过以下 `assets` 语言文件提供翻译覆写与补充：

| 命名空间 | 语言文件 | 词条数 | 覆盖内容 |
| --- | --- | --- | --- |
| `atmospheric-fauna` | `zh_cn.json` / `zh_tw.json` | 各 52 条 | Atmospheric Fauna Cloth Config 配置页分类、子分类、选项与提示文本（简/繁中文） |
| `plaincraft_advancement_localization` | `en_us.json` / `zh_cn.json` | 各 919 条 | RoadWeaver、Towers of the Wild: Modded、Moving Elevators、Incendium 及通用 `tag.item.c.*` 等进度、物品与提示文本 |

> [!NOTE]
> 本仓最初由已部署 JAR 恢复而来（`0.1.0-local` 基线记录见 [RECOVERY.md](RECOVERY.md)），后续演进至 `0.2.0-local` 并合并了 `atmospheric-fauna` 本地化。

## 依赖关系

- `fabricloader`: `>=0.16.0`
- `minecraft`: `1.21.1`
- `suggests`: `atmospheric-fauna`（`*`）
- `breaks`: `plaincraft_atmospheric_fauna_l10n`（`*`）

## 构建方式

环境要求：JDK 21，使用仓库自带 Gradle Wrapper（`compileJava` 无源码属预期行为）。

```powershell
.\gradlew.bat clean build -x test --offline --console=plain
```

如需联网解析缓存依赖，可移除 `--offline`。构建产物输出至 `build/libs/`。

## 整合包当前状态

- 作为整合包客户端常驻语言补丁启用，并与已合并的 `plaincraft_atmospheric_fauna_l10n` 互斥声明。

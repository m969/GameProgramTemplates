# GameProgramTemplates

QuickGameStudio **模板商城**的成品工程模板库：存放模板索引 [`templates.json`](./templates.json)、
`templates/` 下的成品工程整包（zip）与 `previews/` 下的预览图。

QuickGameStudio 的启动器（`Tools/Apps/StudioLauncher`）「模板商城」页签读取本仓库的 `templates.json`，
把选中的模板 zip 安装成 `GamePrograms/` 下的新游戏工程。

> 生态里的工具与依赖索引在 [GameStudioCatalog](https://github.com/m969/GameStudioCatalog)；
> 本仓库只存放成品工程模板，不存工具与依赖源码。

## 目录结构

```text
GameProgramTemplates/
  templates.json          模板索引（唯一真相源）
  templates/<id>.zip      成品工程模板整包
  previews/<name>.png     模板预览图
  LICENSE
```

`templates.json` 里 `source.url`、`preview` 都是**相对本文件的路径**：
远程（GitHub raw）与本地文件两种来源按同一规则解析。

## 索引字段

| 字段 | 说明 |
|------|------|
| `id` / `name` / `version` | 模板标识、显示名、版本 |
| `engine` / `category` / `tags` | `2d` / `3d`、分类、标签（启动器按它们筛选） |
| `summary` / `description` | 一句话与详细说明 |
| `author` / `license` | 来源与许可 |
| `preview` | 预览图相对路径（可省略） |
| `source` | `{ "type": "zip", "url": "templates/xxx.zip", "sha256": "…", "size": 字节数 }` |

## 上架一个模板

1. 把成品工程打成 zip（不含 `node_modules`、`dist`、`package-lock.json`、`*.kra`），放进 `templates/`。
2. 需要预览图就放到 `previews/`，并在索引里写相对路径。
3. 算 zip 的 `sha256` 与字节数，在 `templates.json` 的 `templates` 数组加一条。
4. 提交并推送；启动器安装时会把 `package.json` 的 `name` 与 `vite.config.ts` 的 `port` 改写成目标值。

## 安全约定

模板只当数据解压——启动器不执行包内任何脚本、不自动 `npm install`；
安装前校验 `sha256`、拒绝绝对路径与 `..`、限制单文件与总量大小以及条目数。

## 许可

本仓库以 [MIT License](./LICENSE) 开源。各模板 zip 内如附带第三方资源，遵循其自身许可证。

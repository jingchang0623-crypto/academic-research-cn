# Zotero Word 插件不显示怎么办？安装、修复和首条引用测试

先在 Zotero 桌面端打开**设置 → 引用 → 文字处理软件插件**，看是否可以安装或重新安装 Microsoft Word 插件。完全退出 Word 再安装，重开 Word 后用一份空白文档测试。桌面 Zotero 自带 Word 插件。Zotero Connector 用来在浏览器里保存文献，Word 工具栏由桌面插件加载。 [官方安装说明](https://www.zotero.org/support/word_processor_plugin_installation)

## 先判断卡在哪一步

| 现象 | 优先检查 |
| --- | --- |
| Word 中没有 Zotero 选项卡 | 重新安装插件，查 Word 是否加载了 `Zotero.dotm` |
| 有选项卡，点击引文按钮没有反应 | 桌面 Zotero 是否打开、两个程序是否由同一账户运行，并用空白文档测试 |
| 空白文档正常，原稿报错 | 问题可能在原稿或其中某条引用。先保存副本，再按官方文档定位 |
| 选项卡正常，格式与学校或期刊要求不同 | 在 **Document Preferences** 里切换目标样式，核对 Zotero 条目字段并刷新 |

## 1. 全新安装或重装

1. 从官网下载 Zotero 桌面端，先在电脑上安装并打开桌面版 Microsoft Word，再退出 Word。
2. 打开 Zotero。在「设置 → 引用 → 文字处理软件插件」点 **Install Microsoft Word Add-in**。如果界面已经显示安装过，用 **Reinstall Microsoft Word Add-in**。
3. 保持 Zotero 打开，重新启动 Word。打开一份空白 `.docx`，在顶部功能区找 **Zotero** 选项卡。
4. 安装按钮报错、模板缺失或 Office 受机构管理时，按官方手动安装说明核对实际的 Word 启动文件夹。手动复制使用 Zotero 应用附带的 `Zotero.dotm`。 [Zotero 下载](https://www.zotero.org/download/) · [Zotero 手动安装](https://www.zotero.org/support/word_processor_plugin_manual_installation)

## 2. 选项卡仍然不显示

### Windows

在 Word 打开「文件 → 选项 → 加载项」。查看是否把 `Zotero.dotm` 列入**禁用的应用程序加载项**。如果在禁用名单里，在下方「管理」选「禁用项目」，点「转到」并启用该项，再关闭并重开 Word。

若列表里找不到该模板，在「文件 → 选项 → 高级」进入 **File Locations（文件位置）**，确认 Word 当前使用的 **Startup（启动）** 文件夹，再按 Zotero 官方手动安装说明放入随软件提供的模板。遇到机构安全策略阻止加载，请让本单位 IT 核对对可信模板的设置。 [官方 Windows 排错说明](https://www.zotero.org/support/word_processor_plugin_troubleshooting)

### macOS

在 Word 菜单栏打开 **Tools → Templates and Add-ins**，查看 **Global Templates and Add-ins** 中的 `Zotero.dotm` 是否存在且勾选。如果模板没出现，重新安装后再核对 Word 实际使用的启动文件夹，并按官方手动安装路径检查。 [官方 macOS 排错说明](https://www.zotero.org/support/word_processor_plugin_troubleshooting) · [手动安装路径](https://www.zotero.org/support/word_processor_plugin_manual_installation)

## 3. 选项卡有了，点按钮没反应

保持 Zotero 桌面端开启，并用同一个系统账户运行 Word 与 Zotero。Windows 下检查两者是否使用了不同的权限级别，例如其中一个以管理员身份启动。之后关闭两个程序，再依次开 Zotero 和 Word。在空白本地文档点 **Add/Edit Citation**，先确认能否唤起引用对话框。

如果只有已有稿件失败，将原稿另存一份，再使用 Zotero 的 Word 文档错误排查方法缩小范围。保留含引用域的工作稿，后面仍可刷新文献和更换样式。 [官方插件故障排查](https://www.zotero.org/support/word_processor_plugin_troubleshooting) · [Word 故障文档排查](https://www.zotero.org/support/kb/debugging_broken_documents)

## 4. 插一条引用确认已恢复

1. 在 Zotero 桌面端点「通过标识符添加条目」，输入 DOI `10.1145/362384.362685`，核对作者是 E. F. Codd、年份是 1970。
2. 在空白 Word 文档输入一句话。用 **Add/Edit Citation** 插入这条资料。首次使用时，可在样式对话框选 APA。
3. 换一行，点 **Add/Edit Bibliography**。确认正文能看到类似 **(Codd, 1970)** 的标注，文末有对应论文。
4. 打开 **Document Preferences** 查看或切换样式，再点 **Refresh** 核对文内和文末能更新。能完成这一轮，就可以回到正式稿件。 [示例论文 DOI](https://doi.org/10.1145/362384.362685) · [Zotero Word 插件指南](https://www.zotero.org/support/word_processor_plugin_usage)

需要按 APA 7 或 GB/T 7714 排版时，可以用相应样例核对作者、年份和文献类型。 [APA 7 格式示例](apa-7.md) · [GB/T 7714—2025 格式](gbt-7714.md)

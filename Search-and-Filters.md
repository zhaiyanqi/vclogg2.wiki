# 搜索与过滤

## 选择范围

| 范围 | 数据来源 | 配置与结果 |
| --- | --- | --- |
| 当前 | 当前日志标签 | 结果与正文共用源行身份 |
| 全局 | 选定的已打开文件 | 范围设置选择参与文件，按文件分组 |
| 目录 | 指定磁盘目录 | 设置路径、后缀、是否递归及隐藏目录，命中可按需打开 |

范围按钮选择模式；全局和目录有对应配置入口，也可右键范围控件打开配置。目录搜索使用执行时快照，不持续监测目录新增文件。

## 查询语法

普通模式用 `|` 分隔多个字面关键词，任一关键词匹配即可命中。输入框中直接输入竖线，不要额外输入 Markdown 表格用的反斜杠。

```text
error|timeout|retry
```

查询保留首尾和内部空格。搜索 ` timeout ` 与 `timeout` 的含义不同。要按正则解释模式，显式开启正则，例如：

```regex
ERROR.*request_id=[0-9]+
```

这是逐行正则搜索。实现使用 Rust `regex`，不支持反向引用或 look-around；错误表达式会提示错误，不替换上一份有效结果。使用普通模式时 `. * + ?` 等按字面文字匹配，竖线仍作为多个关键词的分隔符。

## 提交、取消与结果

输入后按 Enter 或点击搜索按钮。搜索期间保留上一份正式画面，完成后统一安装新结果；不展示临时命中预览或扫描进度区域。可以取消，更新的搜索、重载或关闭文件会使旧任务失效。

结果数量上限在设置的“搜索”分类修改：0 为不限，非零值对每个参与文件独立生效，保留源顺序前 N 条匹配。上限影响结果是否完整，导出前应确认没有因上限遗漏所需命中。

## 结果模式

| 模式 | 集合含义 |
| --- | --- |
| 标记与匹配 | 行标记与查询命中合并，同一源行去重 |
| 仅匹配 | 只显示查询命中 |
| 仅标记 | 只显示行标记 |

空查询可用于查看标记；它不是“匹配所有文本”的别名。全局和目录也支持空查询，集合由当前结果模式决定。模式切换后行号仍对应源文件，点结果可查看上下文。

## 按文件设置起止行

在正文、当前结果或跨文件结果的行菜单中，以该源行设置搜索开始/结束位置，也可清除限制。两端都包含；未设终点时延伸至文件末尾，反向范围为空。范围外行立即以低对比度显示，但修改范围不会把尚未重新搜索的旧结果伪装成新结果；再次提交搜索后生效。

边界按文件保存在当前运行期，可随标签传输，不写入 SQLite。重新启动后应重新设置。范围、查询选项与结果数量限制共同决定结果。

## 页内查找

先实际点击要查找的正文或结果区域，再按 Ctrl/⌘+Shift+F。浮层具有独立的大小写、全词和正则开关。普通页内查找将 `|` 当成字面字符，与主搜索的多关键词语法不同。

Enter 查找下一处，Shift+Enter 查找上一处，Esc 关闭。页内查找用于当前阅读区域定位，不替代主搜索的跨文件筛选。

## 历史与预定义过滤器

搜索历史持久化、精确去重、最新优先，可从下拉候选回填。“工具 → 预定义过滤器”管理可复用查询；勾选过滤器按完整查询段加入草稿，正则项可自动开启正则模式。

过滤器按 UUID 识别，不同 UUID 即使内容相同也可以共存。当前导出格式为 v5，兼容较早 JSON、数组和 Qt CONF/INI 输入。云端同步有独立的修订与冲突流程，见[云端过滤器](https://github.com/zhaiyanqi/vclogg2/wiki/Cloud-Filters)。

后续：[结果导出](https://github.com/zhaiyanqi/vclogg2/wiki/Result-Export) · [搜索性能](https://github.com/zhaiyanqi/vclogg2/wiki/Search-Performance) · [标记与高亮](https://github.com/zhaiyanqi/vclogg2/wiki/Marks-and-Highlighting)。


源码依据：[search.rs](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/crates/vclogg-core/src/search.rs) · [search_orchestration.rs](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/crates/vclogg-app/src/workspace/search_orchestration.rs) · [search_limits.rs](https://github.com/zhaiyanqi/vclogg2/blob/65fa1d4fa7f44984825fa84758515a03d2157aeb/crates/vclogg-app/src/workspace/search_limits.rs)。

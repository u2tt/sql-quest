<div align="center">
  <h1>SQL 闯关训练场</h1>
  <p>在浏览器里写 SQL、运行 SQLite，用真实查询结果逐关练习。</p>
  <p><a href="https://u2tt.github.io/sql-quest/"><strong>在线体验</strong></a> &nbsp;·&nbsp; <a href="https://raw.githubusercontent.com/u2tt/sql-quest/main/dist/sql-quest.html"><strong>下载离线单文件版</strong></a></p>
  <p>
    <a href="https://github.com/u2tt/sql-quest/stargazers"><img src="https://img.shields.io/github/stars/u2tt/sql-quest?style=flat-square" alt="GitHub Stars"></a>
    <a href="https://github.com/u2tt/sql-quest/blob/main/LICENSE"><img src="https://img.shields.io/github/license/u2tt/sql-quest?style=flat-square" alt="MIT License"></a>
    <a href="https://github.com/u2tt/sql-quest"><img src="https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=flat-square" alt="JavaScript"></a>
    <a href="https://u2tt.github.io/sql-quest/"><img src="https://img.shields.io/badge/demo-GitHub%20Pages-222222?style=flat-square" alt="GitHub Pages 在线体验"></a>
    <img src="https://img.shields.io/badge/engine-SQLite%20(sql.js)-003B57?style=flat-square" alt="SQLite via sql.js">
    <a href="https://github.com/u2tt/sql-quest/blob/main/package.json"><img src="https://img.shields.io/badge/package%20manager-pnpm%2011.25.0-F69220?style=flat-square" alt="pnpm 11.25.0"></a>
  </p>
</div>


---

<p align="center">
  <img src="docs/screenshots/main.jpg" width="960" alt="SQL 闯关主界面：用递归 CTE 展开课程先修链，右侧显示校园选课库表结构与数据">
</p>
<p align="center"><em>主界面示例：查询课程先修链时，右侧自动切换到校园选课库。</em></p>

<p align="center">
  <img src="docs/screenshots/diff.jpg" width="960" alt="判题差异面板：对照期望结果与 COUNT(*) 错误计数得到的实际行">
</p>
<p align="center"><em>差异示例：LEFT JOIN 中使用 COUNT(*) 会把没有订单的客户计为 1，面板会列出不匹配的行。</em></p>

## 项目简介

SQL 闯关训练场是一个原生 HTML、CSS、JavaScript 与 sql.js 构成的浏览器 SQL 练习工具。SQL 由浏览器内的 SQLite 引擎执行，不需要配置数据库服务器。

题库共 **50 关**：基础篇 8 章、39 关，使用书店业务库；进阶篇 3 章、11 关，使用校园选课库。内容从查询与筛选、聚合、连接和子查询，延伸到窗口函数、CTE、递归查询及数据增删改。

## 特点

- **运行 SQL 而不是比对文本**：参考 SQL 生成期望结果，再按关卡规则比较列名、行集合、行顺序或单值。
- **指出结果差异**：未通过时可查看缺少或多出的行；部分关卡还会检查 SQL 是否包含指定关键字，作为轻量提示，但不能完全阻止硬编码结果。
- **练习辅助**：提供 SQL 自动补全、语法高亮、格式化、提示与参考答案；右侧可查看表结构和示例数据。
- **可重复运行关卡**：每次运行前恢复本关打开时保存的数据库快照；成功的 DML 修改会留在当前数据库状态，并可能进入之后打开关卡时捕获的快照。

## 使用

- 在线打开：[u2tt.github.io/sql-quest](https://u2tt.github.io/sql-quest/)
- 离线使用：下载上方的单文件版，保存后双击打开。`dist/sql-quest.html` 已内联页面代码、依赖、WASM 与题库数据，可在 `file://` 下运行。
- 示例数据库：仓库另附 [书店库](dist/bookstore.sql) 和 [校园选课库](dist/campus.sql) 两份 `.sql` 文件。

## 数据与隐私

SQL 在浏览器本地执行。通关记录、每关草稿和设置保存在当前浏览器的 `localStorage`；不提供账号或云端进度同步。若浏览器禁用了本地存储，存档无法跨会话保留。

## 开发

需要 Node.js 和 pnpm。仓库声明的包管理器版本为 pnpm 11.25.0。

```bash
git clone https://github.com/u2tt/sql-quest.git
cd sql-quest
pnpm install
pnpm run serve
```

默认本地预览地址为 `http://127.0.0.1:8123`；可通过 `PORT` 环境变量覆盖端口。常用命令：

```bash
pnpm run verify  # 校验关卡参考答案、约束、起始代码与 DML probe
pnpm run build   # 重新构建 vendor 文件、离线 HTML 和示例数据库
```

## 范围说明

题库和执行器以 SQLite 为目标，适合练习 SQLite 语法与查询思路；它不是 MySQL 或 PostgreSQL 的兼容环境。

## 许可证

[MIT](LICENSE)。

# 学习地图页面：数据结构与操作

模板：`assets/learning-map.html`。这个页面是通用的，**所有主题共用同一份 HTML**，内容全部来自数据库，所以 Claude 永远不需要改 HTML，只读写数据。

## 发布一个新地图

1. 把 `assets/learning-map.html` 复制到工作目录（例如 `learning-map/index.html`），不要改内容。
2. `publish_files`：`files=[{as:"index.html", path:<复制后的路径>}]`，`title="<主题> · 学习地图"`，`icon="map"`。
3. `declare_capabilities`：`base_version` 用上一步返回的 version，`capabilities={"db":{},"user":{},"sample":{}}`。
   - `db`：存地图和问答，Claude 也能读回来
   - `sample`：页面里直接调用 Claude 做苏格拉底式问答（第一次使用时页面会请用户允许）
   - `user`：判断当前查看者有没有写权限
4. `db_write` 一次写入（新文档不需要 ifVersion）：`lm/meta`、`lm/tree`，可选写几个 `threads/<nodeId>`。

## 文档结构

### `lm/meta`
```json
{
  "topic": "236201 数据的处理与表示",
  "goal": "跟上课程、能独立做作业",
  "depth": "会用会算 + 理解推导",
  "learner": {
    "summary": "一两句话的学习者画像：背景、强项、缺口、讲法建议",
    "levels": {"线性代数": 3, "概率论": 0}
  }
}
```
`levels` 就是诊断结果，0 没听过 / 1 听过 / 2 会用说不清 / 3 能讲清并迁移。页面把它画成条形，并原样放进页面内导师的提示词里。

### `lm/tree`
```json
{"nodes": [
  {"id":"root","title":"主题","status":"learning","hook":"开场问题"},
  {"id":"m1","parent":"root","title":"模块","status":"todo","hook":"..."},
  {"id":"a1","parent":"m1","title":"概念","status":"todo","order":1,"hook":"...","points":["要点"],"prereqs":["b1"]}
]}
```
| 字段 | 说明 |
|---|---|
| `id` | 只用字母、数字、`_ - . ~`；整棵树内唯一 |
| `parent` | 父节点 id；没有父节点就是根，只能有一个根 |
| `status` | `mastered` / `learning` / `todo` / `gap`（前置缺口）/ `skipped`（已会·跳过） |
| `order` | 推荐学习顺序，整数，只给叶子节点；卡片右上角会显示它。页面里新增的节点为 null |
| `hook` | 苏格拉底式开场问题。卡片上显示前两行，打开卡片时作为导师的第一句话（还没有对话时） |
| `points` | 掌握后的 1–5 条要点（可含 `$LaTeX$`），显示在卡片详情顶部 |
| `prereqs` | 跨分支前置节点的 id，画成虚线 |

页面写 `lm/tree` 时总是**整份覆盖**（状态变化、新增子卡片）。

### `threads/<nodeId>`
```json
{"messages":[{"role":"tutor","text":"...","t":1733350000000},{"role":"me","text":"...","t":...}]}
```
`role` 只有 `tutor`（导师）和 `me`（学习者）。最多保留 80 条。

## Claude 读写时的规则

- 读：`db_get` `lm/tree`、`lm/meta`、`threads/<id>`；`db_list` 集合 `threads` 可以看哪些节点有问答。
- 写已有文档必须带 `ifVersion`（从最近一次读或写拿到）；版本冲突就重新读再写。用户可能正在页面里学习，所以**先读再写**，在读到的最新内容上改，不要用自己记忆中的旧版本覆盖。
- 改单个节点的状态：读 `lm/tree` → 在 nodes 数组里改那一个节点 → `set` 整份写回。
- 在对话里教了某个节点：把这段对话的要点追加到 `threads/<id>`（`role` 用 `tutor`/`me`），学会后把节点改成 `mastered` 并写上 `points`。这样页面和对话的进度一致。
- 一次只发一个 `db_write`。

## 找回已有地图

用户说“继续学 X”时：`list_artifacts`（query 用主题词或“学习地图”）→ 找到对应 slug → `db_get lm/tree`。

## 没有 Artifact 工具或数据库时

把 `{"meta":…, "tree":…, "threads":…}` 填进模板里的 `<script type="application/json" id="seed">{}</script>`（JSON 里每个 `<` 写成 `<`），把 HTML 作为文件发给用户。这时页面能看、能点，但不能保存进度，也可能不能在页面里问 Claude；用户可以点“复制进度”把状态贴回对话。

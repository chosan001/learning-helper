# learning-helper

一个 Claude skill：系统化学习教练。

- **先诊断**：在对话里自适应提问，定位你在该领域的知识边界（0–3 级）
- **再生成学习地图页面**：一个独立页面，左边是可缩放的树状知识地图，卡片按掌握状态着色、标出推荐学习顺序；点任意卡片，右侧展开这张卡片里的问答
- **苏格拉底式分块学习**：每张卡片一个核心想法，页面内置导师按你的水平提问引导；可以要提示、要直接讲、要检验
- **追问出新卡片**：在导师的话里选中一段文字，就能从它分出一张子卡片；也能把一张卡片拆成更小的子卡片
- **进度同步**：页面自动保存，回到对话说“继续学 X”，Claude 会读回进度接着教

## 文件

```
learning-helper/
├── SKILL.md                    # 流程与教学规则
├── assets/learning-map.html    # 学习地图页面模板（所有主题共用）
└── references/learning-map.md  # 页面的数据结构与发布步骤
```

## 安装

把整个 `learning-helper` 文件夹打包成 zip 上传到 Claude 的 Skills；Claude Code 则放到 `~/.claude/skills/learning-helper/`。

学习地图页面需要 Claude 的 Artifact 功能（数据库 + 页面内调用 Claude）。没有时会退回成一个可查看的 HTML 文件，在对话里教学。

## 使用

> 用 learning_helper 教我凸优化
>
> 我想从零学 PyTorch
>
> 继续学 236201

学习中随时可以说：`直接讲` / `跳过` / `太简单` / `太难` / `换个例子`。

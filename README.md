# page-design

按固定问答生成页面 UI 高保真设计图：先确认类型（网页 / H5 / 小程序）、主题、功能模块与 UI 风格，再建议出图张数，确认提示词后用 `gpt-image-2-vip` 出 4K 图。落地页 / 多模块优先按区块多图，不硬做超长图。

兼容 [Agent Skills](https://agentskills.io/) 与 [skills.sh](https://skills.sh/) 约定。

## 安装

```bash
# 推荐：全局 + Cursor
npx skills add ai-luoxue/page-design -g -a cursor -y

# 仅查看仓库内检测到的 skill
npx skills add ai-luoxue/page-design -l

# 仅当前项目
npx skills add ai-luoxue/page-design -y

# 已安装过则更新
npx skills update
```

## 用法

新开 Agent 对话，例如：

- 「设计一个页面」
- 「画个小程序 UI」
- 「出一张落地页设计图」

Agent 会先问答、确认提示词，再出图；不要先出图、不要先写页面代码。

## 仓库结构

```text
skills/
  page-design/
    SKILL.md
    prompt-template.md
```

## License

MIT

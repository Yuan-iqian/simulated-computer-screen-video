# simulated-computer-screen-video

制作高真实感“模拟电脑使用 / 实拍穿屏 / 桌面交互”视频的通用 AI 技能包（Agent Skill）。

适用于以下三类常见场景，不绑定特定剧情，也不锁死任何单一剪辑或开发工具：

- **剧情 / 悬疑桌面短片**：电脑叙事、桌面心理片、手机与电脑跨屏联动、实拍穿屏闭环。
- **软件 / 网站 / AI 产品功能演示**：高可读性的真实操作流程、微斜透视与克制景深包装。
- **教程 / 汇报录屏质感升级**：把平淡的普通录屏升级为平滑聚焦运镜与帧级拟音质感。

---

## 目录结构

```text
simulated-computer-screen-video/
├── SKILL.md                                  # 技能主入口（含触发元数据、6 步 SOP 与红线）
├── README.md                                 # 本仓库说明
└── references/                               # 按需加载的分册参考手册
    ├── 01-场景类型与工具选型指南.md            # 三类场景分型 + 零代码 / 专业后期 / 代码自动化三档选型
    ├── 02-桌面界面与实拍穿屏衔接规范.md        # 日常桌面与中文输入法细节、实拍清单、无缝穿屏接缝
    ├── 03-三大视觉质感配方.md                  # 连续防抖运镜、25%-35% 自然摩尔纹、手机贴屏与微闪屏
    └── 04-音画同步与零缺陷验收标准.md          # 帧级音画同步、小样先审流程、7 项零缺陷终检门禁
```

---

## 安装与使用

将本仓库中的 `SKILL.md` 与 `references/` 目录放到对应 AI 工具的全局技能目录下即可自动发现：

- **Antigravity**：`~/.gemini/config/skills/simulated-computer-screen-video/`
- **Codex / 通用 Agent**：`~/.agents/skills/simulated-computer-screen-video/`

安装完成后，在新对话中直接描述需要制作的模拟电脑操作、手机拍屏或实拍穿屏视频需求，或直接指定按 `simulated-computer-screen-video` 技能执行即可。

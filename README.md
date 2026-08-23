# SaveXTube Skills

SaveXTube 相关的 Agent Skills 集合。

| Skill | 用途 |
| --- | --- |
| `codex-pet-builder` | 创建、规范化、校验并打包 Codex Pet |
| `savextube-skin-builder` | 创建、校验并打包 SaveXTube Desktop 皮肤 |
| `savextube` | 通过 `sxt` CLI 管理下载、历史、订阅、设置和媒体处理 |

## 安装

克隆仓库后，将需要的完整目录复制到 Agent 的 skills 目录。例如 Codex：

```bash
git clone https://github.com/renlixing87/savextube-skills.git
cp -R savextube-skills/codex-pet-builder ~/.codex/skills/
cp -R savextube-skills/savextube-skin-builder ~/.codex/skills/
cp -R savextube-skills/savextube ~/.codex/skills/
```

重启 Agent 后生效。`codex-pet-builder` 的图片处理脚本需要 Python Pillow。

每个目录都是独立 skill，具体使用方法见对应的 `SKILL.md`。

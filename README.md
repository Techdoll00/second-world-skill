# Second World · 第二个世界

> I never knew this photograph could be seen this way.

A creative Agent Skill for discovering unexpected visual worlds inside everyday photographs. It turns real photographs into poetic editorial collages rather than applying a fixed decorative template.

## What it does / 功能

- Reads the actual photograph and identifies meaningful visual structures.
- Reimagines those structures as physical interactions, using minimal hand-drawn figures only when needed.
- Preserves the photograph's subject, gesture, natural color and lighting.
- Creates a portrait 3:4 collage with equal photographic and ivory-paper zones.
- Uses an available image editing tool; if none is available, returns a tailored editing prompt instead.

上传一张照片，AI 会从真实画面中寻找隐含的视觉关系，将它延伸成一个有趣的第二世界。不是套滤镜，也不是固定模板。

## Install / 安装

The self-contained skill is [skills/second-world/SKILL.md](skills/second-world/SKILL.md).

Clone or download this repository, then copy the `skills/second-world` folder to the skills directory supported by your agent. For example, for Codex (using a shell):

```sh
git clone https://github.com/Techdoll00/second-world-skill.git
mkdir -p ~/.agents/skills
cp -R second-world-skill/skills/second-world ~/.agents/skills/
```

For agents with different skill directories, use the directory documented by your client. Alternatively, paste the SKILL.md content into a multimodal assistant and attach your photograph.

## Usage / 使用

Attach a photo and ask:

> Use $second-world to discover a second world in this photograph.

> 使用 second-world，把这张照片变成一张有诗意的第二世界拼贴海报。

Example concepts (not fixed templates): a cord becomes a thread wound by a tiny figure; a reflection becomes a pool someone can enter; an architectural line becomes a path.

## Requirements / 依赖

A vision-capable agent and access to an image-editing model are needed to render finished images. The skill itself is plain Markdown, has no executable dependencies, and does not install or call a particular image provider. Exact output fidelity depends on the host's editing capabilities.

Created by Kin / @Techdoll00.

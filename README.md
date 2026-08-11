# C++ Engineering Skills

本仓库保存三项可独立安装的 Codex 技能：

- 根目录：`cpp-coding-standards`，负责 C++ 编码、可读性、性能、静态多态和基础构建规则；
- `skills/cpp-auditability-cleanup`：负责功能完成后的可审计性清理；
- `skills/cmake-vcpkg-engineering`：负责 CMake/vcpkg 构建、依赖、triplet、工具链和生成命令验证。

## 安装

安装根级 `cpp-coding-standards`：

```bash
mkdir -p ~/.codex/skills
git clone git@github.com:tyx3211/cpp-coding-standards.git ~/.codex/skills/cpp-coding-standards
```

另外两项技能需要从仓库子目录单独安装。已有本地仓库时可以执行：

```bash
cp -a ~/.codex/skills/cpp-coding-standards/skills/cpp-auditability-cleanup ~/.codex/skills/
cp -a ~/.codex/skills/cpp-coding-standards/skills/cmake-vcpkg-engineering ~/.codex/skills/
```

如果把仓库维护在普通源码目录，也可以把上述源路径换成对应 clone 路径。更新后重新启动 Codex 或开启新任务，
使技能目录被重新发现。

## 使用

在 Codex 对话中按需引用 `$cpp-coding-standards`、`$cpp-auditability-cleanup` 或
`$cmake-vcpkg-engineering`。

## 目录结构

- 根级 `SKILL.md`、`references/`、`agents/`：`cpp-coding-standards` 技能；
- `skills/<skill-name>/`：其它可独立安装技能。

## 注意

部分参考文档包含与作者本机环境相关的路径或约定（例如 `/ext1/user/...`、`/tmp/tyx`）。在其他环境复用时需要按实际情况调整。

## License

MIT

# yoho-refactor

为代码结构调整保留可核对的行为基线。适用于拆分大文件、收拢重复实现与解耦跨模块依赖。随附只读 Git 核对脚本，可区分代码搬移和其他改动，并记录文件行数与测试变化。

## 安装

```bash
npx skills add Yohoia/yoho-refactor --skill yoho-refactor
```

通过自然语言触发，也可在支持的工具里输入 Skill 名称。例如，请求“用 yoho-refactor 拆分单一模块，先核对调用点和局部测试”。

## 核对重构差异

需要 Python 3.10+ 和 Git。运行以下命令可读取已暂存的差异。

```bash
python3 scripts/refactor_check.py --workspace /path/to/project --staged
```

跨分支核对时可改用 `--base <目标分支>`。执行细节见 [SKILL.md](SKILL.md) 与[安全重构操作手册](references/safe-refactor-playbook.md)。

由 Yohoia 维护，按 [MIT 许可证](LICENSE) 分发。

# two-rounds-then-rethink

[English](README.md) | **简体中文**

带停止规则的「实现 → 复核 → 修复」循环。每次改动都交给只读的独立复核；复核意见先分诊再修；每次修复只对它自己的提交做聚焦复核。修了两轮，复核仍报严重问题时，停止打补丁：说出那个不断制造漏洞的机制，换一种让性质由构造保证的结构——复用而不是镜像、采样而不是投递、按同一性证明、单一归属，或者做减法。

## 安装

```bash
npx skills add shaokeyibb/hikarilan-skills --skill two-rounds-then-rethink
```

加上 `-g` 则装到用户级，而不是当前项目。

完整内容见 [SKILL.md](SKILL.md)；合集里的其他 skill 见[仓库首页](../../README.zh-CN.md)。

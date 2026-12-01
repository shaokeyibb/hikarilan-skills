# two-rounds-then-rethink

**English** | [简体中文](README.zh-CN.md)

An implement → review → fix loop with a stopping rule. Every change is reviewed independently and read-only, every finding is triaged before it is fixed, and each fix gets a focused review of its own commit. When a review still reports serious problems after two fix rounds, the agent stops patching, names the mechanism that keeps producing holes, and changes the structure so the property holds by construction: reuse instead of mirroring, sample instead of delivering, prove by identity, one owner, or subtract.

## Install

```bash
npx skills add shaokeyibb/hikarilan-skills --skill two-rounds-then-rethink
```

Add `-g` to install for your user rather than for the current project.

The full skill is in [SKILL.md](SKILL.md); the rest of the collection is listed in the [repository README](../../README.md).

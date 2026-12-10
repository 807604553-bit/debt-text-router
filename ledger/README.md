# 决策账本

真本在 `D:\DSH-Home\storages\dsh-effort-router\decisions.jsonl`，本目录只放口径说明和定期快照，不复制活账本，避免两份对不上。

## 格式

一行一次路由判定（JSONL）：

```json
{"ts": "...", "input": "...", "tier": "hard", "provider": "...", "result": "applied"}
```

## 口径（2026-12-10 今日）

- 122 行：qianfan 102 / workbuddy 20
- rescue 12
- skip:manual 23 对 not-applied 23（两者相等，说明手动跳过都被正确记录）
- 活账本跨 11-17 到 12-10 共 **1201 行**

## 核对法

WorkBuddy 审分流配置时给的数字全对得上——这说明它真读了 `decisions.jsonl`，不是套模板。数字对得上比它的结论更有用。跑法：

1. 数总行数、按 provider 分组计数。
2. 数 rescue / skip:manual / not-applied。
3. 拿真实失败文本去撞 `hard_credit` 那类死分支，看有没有命中。

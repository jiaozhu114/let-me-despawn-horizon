# Let Me Despawn for Horizon

[English](README.md) | 中文

**`let-me-despawn`** 的 Horizon 移植版，原作者 **frikinjay** — <https://github.com/frikinjay/let-me-despawn> — LGPL-3.0，逐行为复刻。

## 它做什么

Minecraft 原版在生物捡起或装备物品的那一刻就把它标记为持久（persistent），而持久生物永远不会自己消失。持久生物是实体卡顿的最大来源之一，装了模组的世界因为刷更多生物而更糟。

这个模组让这些生物重新走正常的消失检查。它们捡起的东西会先掉在地上，所以什么都不会丢。

用命名牌命名的生物仍然永远不会消失。

## 工作原理

原模组在 `Mob.setItemSlotAndDropWhenKilled` 里清除 `persistenceRequired`，并在 `Mob.checkDespawn` / `Mob.remove` 里掉落装备。

Horizon 的 `MobRef::set_persistence_required` 只能设置这个标志，不能清除；`Hooks::mob_despawn` 给出的只读 host 也拒绝这里需要的读取。所以整个检查放在 **`entity_tick_pre`** 里跑，它有可写的 host：

1. 一个生物如果只是因为带着装备才持久、没有自定义名称、并且 Minecraft 原版自己的 `Mob.checkDespawn` 规则会把它丢弃，就把它的装备掉在脚下。
2. 它在**下一** tick 被移除，这样物品不会被一起带走。

`entity_tick_pre` 位于 `entity_tick_listened` 之后：挂接它的模组必须同时挂接那个门并设置 `listened`，否则游戏不会通知任何实体的 tick。

### 复现 Minecraft 原版的消失规则

`Mob.checkDespawn` 在以下任一条件成立时丢弃一个非持久生物：

- 它离所有玩家的距离都超过该类别的消失距离（128 格，水生环境生物 64 格），或
- 它已经空闲超过 600 tick、1/800 的随机判定命中、且 32 格内没有玩家。

两个条件都不满足的生物留在原地，和装这个模组之前完全一样。

## 与原模组的差异

| | 原模组（Fabric/NeoForge） | 本移植（Horizon） |
|---|---|---|
| 如何清除持久 | 在 mixin 里 `persistenceRequired = false` | 不清除；直接丢弃生物，可见结果相同 |
| 检查在哪里跑 | `Mob.checkDespawn` mixin | `entity_tick_pre`，由 `entity_tick_listened` 门控 |
| 装备掉落 | `checkDespawn` / `remove` 里的 `spawnAtLocation` | `EntityRef::spawn_at_location`，在移除前一 tick |
| 哪些物品会掉 | 只有标记了 `picked` 的 | 生物的所有装备槽 |
| 配置文件（`mobNames`） | `config/letmedespawn.json` | 未移植；所有带装备的持久生物都会被处理 |
| `/letmedespawn` 命令 | 添加/移除生物名称 | 未移植 |
| 叠加名称匹配（`Almanac.matchesStackedName`） | 消失前会查询 | 未移植；任何自定义名称都会保住生物 |
| 已加载但不 tick 的区块里的生物 | 由 `checkDespawn` 处理 | 不处理；`entity_tick_pre` 只对正在 tick 的实体触发 |

「哪些物品会掉」这一行是唯一可见的差异：原模组用 `picked` NBT 标签标记捡起的物品堆，只掉那些；而 Horizon 没有生物拾取钩子可以标记，所以每个槽都会掉。实际效果就是：一个刷出来时戴着头盔、后来又捡了剑的生物，两样都会掉。

## 构建

```sh
horizon-launcher native-build path/to/let_me_despawn --trust-native-code
```

原生模组由启动器按 `[native]` 表固定的 SDK 编译进游戏；只跑 `cargo horizon-mod build` 产出的 `.hmod` 游戏不会加载。

## 致谢

- **frikinjay** — 原模组 `let-me-despawn`：<https://github.com/frikinjay/let-me-despawn>。
- Horizon 项目 — 本模组所针对的模组 API。

## 许可

本移植为 **LGPL-3.0**，与原模组一致。见 `LICENSE`。

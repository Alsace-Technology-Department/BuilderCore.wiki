# BuilderCore功能

## 刷怪蛋放置和生物变色机制

- **刷怪蛋放置**: 玩家可以使用刷怪蛋在游戏中生成生物。如果玩家蹲下左右键，将生成面向你的幼年/成年生物，并且生物的AI被禁用，使其不会自主移动。
- **生物变色**: 使用调试棒（Debug Stick）点击特定生物（如猫和马）时，可以改变它们的颜色或样式。这需要玩家拥有`buildercore.protect.place`权限。

## TP 和 Back 机制

- **TP 机制**: 支持玩家在同一世界内或跨世界进行传送。玩家需要拥有相应的权限节点才能使用这些命令。
- **Back 机制**: 允许玩家返回到之前的位置，支持多级回溯。这个功能通过记录玩家的历史位置实现，玩家可以通过命令回到之前的任意位置。

## 方块

- **放置珊瑚失活**: 当珊瑚被放置在非水下环境时，通常会失活变成死珊瑚。BuilderCore插件可以阻止这一过程，保持珊瑚的活性。
- **Slab拆除机制**: 玩家可以单独移除双层Slab的上半部分或下半部分，而不是整个方块被破坏。这需要玩家拥有`buildercore.commands.slab`权限。

## 光源方块亮度切换

- 允许非OP玩家通过点击光源方块来调整其亮度级别。

## Protect 权限节点

**Protect 权限节点** (`buildercore.protect.*`): 这一系列权限控制了玩家对于特定事件和行为的访问权限，如放置特定物品、改变生物颜色等。

### 方块破坏与放置

- `buildercore.protect.break`
  - 描述：控制玩家是否有权限破坏方块。
- `buildercore.protect.place`
  - 描述：控制玩家是否有权限放置方块。

### 与方块交互

- `buildercore.protect.interact`
  - 描述：控制玩家是否有权限与大多数方块进行交互。
- `buildercore.protect.lectern`
  - 描述：控制玩家是否有权限与讲台交互，包括阅读上面的书。

### 方块点燃与告示牌修改

- `buildercore.protect.ignite`
  - 描述：控制玩家是否有权限点燃方块。
- `buildercore.protect.sign`
  - 描述：控制玩家是否有权限修改告示牌内容。

### 展示框与盔甲架

- `buildercore.protect.item_frame`
  - 描述：控制玩家是否有权限放置、破坏或与展示框交互。
- `buildercore.protect.armor_stand`
  - 描述：控制玩家是否有权限放置、破坏或与盔甲架交互。

### 其他保护

- `buildercore.protect.farmland`
  - 描述：控制玩家是否有权限践踏农田。
- `buildercore.protect.dragon_egg`
  - 描述：防止末影龙蛋被任何方式移动。

## Warp 设置和显示机制

- **设置传送点**: 玩家可以在当前位置设置一个传送点（Warp），供以后使用。这需要`buildercore.commands.setwarp`权限。
- **权限**: 玩家只有拥有进入这个warp点所在世界的权限才能显示并传送。
- **显示和使用传送点**: 玩家可以查看所有有权限传送的传送点，并且可以点击传送到任意一个传送点。
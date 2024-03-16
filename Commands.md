# BuilderCore 命令列表

## 插件命令

- `/buildercore`
    - **权限**: `buildercore.admin`
    - **用法**: `/buildercore` - 显示插件主命令信息。
- `/whois`
  - **权限**: `buildercore.commands.whois`
  - **用法**: `/whois <player>` - 查看玩家信息。

## 飞行和移动

- `/fly [player]`
    - **权限**: `buildercore.commands.fly`
    - **用法**: `/fly [player]` - 设置自己或指定玩家的飞行状态。

- `/speed <speed> [player]`
    - **权限**: `buildercore.commands.speed`
    - **用法**: `/speed <speed> [player]` - 设置自己或指定玩家的移动速度。

## 游戏模式

- `/gamemode <mode> [player]`
    - **权限**: `buildercore.commands.gamemode`
    - **用法**: `/gamemode <mode> [player]` - 设置自己或指定玩家的游戏模式。
    - **别名**: `/gm <mode> [player]`

## 天气和时间

- `/weather <type>`
    - **权限**: `buildercore.commands.weather`
    - **用法**: `/weather <type>` - 设置所在世界的天气。

- `/pweather <type> [player]`
    - **权限**: `buildercore.commands.pweather`
    - **用法**: `/pweather <type> [player]` - 设置自己或指定玩家的个人天气。

- `/time <time> [world]`
    - **权限**: `buildercore.commands.time`
    - **用法**: `/time <time> [world]` - 设置所在世界或指定世界的时间。

- `/ptime <time> [player]`
    - **权限**: `buildercore.commands.ptime`
    - **用法**: `/ptime <time> [player]` - 设置自己或指定玩家的客户端时间。

## 传送命令

- `/back`
    - **权限**: `buildercore.commands.back`
    - **用法**: `/back` - 返回上一个位置。

- `/tp <destination>`
    - **权限**: `buildercore.commands.tp`
    - **用法**: `/tp <destination>` - 传送到指定玩家或坐标。

- `/tpignore`
    - **权限**: `buildercore.commands.tpignore`
    - **用法**: `/tpignore` - 忽略传送请求。

- `/tphere <player>`
    - **权限**: `buildercore.commands.tphere`
    - **用法**: `/tphere <player>` - 将指定玩家传送到你的位置。

- `/tpahere <player>`
    - **权限**: `buildercore.commands.tp`
    - **用法**: `/tpahere <player>` - 向玩家发送传送请求。

- `/tpaccept`
    - **权限**: `buildercore.commands.tp`
    - **用法**: `/tpaccept` - 同意传送请求。

- `/tpdeny`
    - **权限**: `buildercore.commands.tp`
    - **用法**: `/tpdeny` - 拒绝传送请求。

## 家命令

- `/home <name>`
    - **权限**: `buildercore.commands.home`
    - **用法**: `/home <name>` - 传送到指定家。

- `/homes`
    - **权限**: `buildercore.commands.homes`
    - **用法**: `/homes` - 查看所有设置的家。

- `/sethome <name>`
    - **权限**: `buildercore.commands.sethome`
    - **用法**: `/sethome <name>` - 在当前位置设置一个家。

- `/delhome <name>`
    - **权限**: `buildercore.commands.delhome`
    - **用法**: `/delhome <name>` - 删除指定的家。

## 传送点命令

- `/warp <name>`
    - **权限**: `buildercore.commands.warp`
    - **用法**: `/warp <name>` - 传送到指定传送点。

- `/warps`
    - **权限**: `buildercore.commands.warps`
    - **用法**: `/warps` - 查看所有设置的传送点。

- `/setwarp <name>`
    - **权限**: `buildercore.commands.setwarp`
    - **用法**: `/setwarp <name>` - 在当前位置设置一个传送点。

- `/delwarp <name>`
    - **权限**: `buildercore.commands.delwarp`
    - **用法**: `/delwarp <name>` - 删除指定的传送点。

## Alias 命令

- `//twist`
    - **权限**: `buildercore.aliases`
    - **用法**: `/twist` - 快捷执行创世神deform指令。

- `//scale`
    - **权限**: `buildercore.aliases`
    - **用法**: `/scale` - 快捷执行创世神deform指令。

- `//derot`
    - **权限**: `buildercore.aliases`
    - **用法**: `/derot` - 快捷执行创世神deform指令。

- `//cub`
    - **权限**: `buildercore.aliases`
    - **用法**: `/cuboid` - 快捷执行创世神sel指令。
    - **别名**: `/cuboid`

- `//con`
    - **权限**: `buildercore.aliases`
    - **用法**: `/convex` - 快捷执行创世神sel指令。
    - **别名**: `/convex`

- `/u`
    - **权限**: `buildercore.aliases`
    - **用法**: `/undo` - 快捷执行创世神undo指令。
    - **别名**: `//undo`

## BuilderTools 命令

- `/advfly`
    - **权限**: `buildercore.commands.advfly`
    - **用法**: `/advfly` - 开关更好的飞行模式。

- `/debugstick`
    - **权限**: `buildercore.commands.debugstick`
    - **用法**: `/debugstick` - 获取调试棒，用于编辑方块的状态。

- `/head <player>`
    - **权限**: `buildercore.commands.head`
    - **用法**: `/head <player>` - 获取指定玩家的皮肤头颅。

- `/hat <player>`
  - **权限**: `buildercore.commands.hat`
  - **用法**: `/hat <player>` - 将手中物品放到头上。

- `/nightvision`
    - **权限**: `buildercore.commands.nightvision`
    - **用法**: `/nightvision` - 获取永久夜视效果。
    - **别名**: `nv`, `n`

- `/noclip`
    - **权限**: `buildercore.commands.noclip`
    - **用法**: `/noclip` - 开关自动穿墙模式。
    - **别名**: `nc`

- `/slab`
    - **权限**: `buildercore.commands.slab`
    - **用法**: `/slab` - 开关半砖破坏模式，允许玩家直接破坏半砖而不是整个方块，默认开。

## ItemEdit 命令

- `/itemname <name>`
    - **权限**: `buildercore.commands.itemname`
    - **用法**: `/itemname <name>` - 修改手中物品的名称。
    - **说明**: `<name>`参数支持颜色代码，允许玩家为物品名称设置不同的颜色和格式。

- `/itemnbt`
    - **权限**: `buildercore.commands.itemnbt`
    - **用法**: `/itemnbt` - 显示手中物品的NBT数据。
    - **说明**: 此命令允许玩家查看手中物品的详细NBT数据，有助于高级物品编辑和调试。

- `/itemcolor <color>`
    - **权限**: `buildercore.commands.itemcolor`
    - **用法**: `/itemcolor <color>` - 修改手中皮革装备的颜色。
    - **说明**: `<color>`参数需要是十六进制颜色代码（如`#FF0000`代表红色）。此命令仅适用于皮革装备（头盔、胸甲、裤子、鞋子）。

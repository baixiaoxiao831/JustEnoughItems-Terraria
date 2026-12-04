# Just Enough Items: Terraria Edition · 更新日志 / Changelog

## JEI 0.1.112

### 简体中文

- 配方查询窗口现在可以拖拽调整大小。按住窗口右下角，左右拖动可缩放配方卡、文字和按钮，上下拖动可调整窗口高度。配方会按新高度重新分页，松开鼠标即可保存布局。
- 在「JEI 个人设置 → 自定义布局」中，可以关闭拖拽或直接调整缩放和高度。拖拽默认开启，将两项数值都设为 100% 即可恢复默认大小。

### English (machine translation)

- Drag the bottom-right corner of the recipe window to resize it. Drag horizontally to scale the recipe cards, text, and buttons, or vertically to change the window height. Recipes are repaginated to fit, and releasing the mouse saves your layout.
- Under JEI client settings → Custom layout, you can turn off drag-to-resize or set the zoom and height directly. Dragging is enabled by default. Set both values to 100% to restore the default size.

## JEI 0.1.111

### 简体中文

- 打开魔法存储的存储终端或制作终端时，右侧会显示 JEI 物品目录。在制作终端里查看 JEI 配方，点击配方卡上的「＋」，即可回到魔法存储并选中这张配方。同一物品有多种做法时，也能选中你正在看的那一种。
- 魔法存储联动默认开启。启用 Magic Storage 后，可在「JEI 魔法存储联动」配置里关闭右侧目录和配方选择。
- 想用回泰拉瑞亚原版合成界面，可以在「JEI 个人设置」里关闭「在原生背包合成界面显示 JEI」。如果启用了 1.4.5 + QOL Fixes 的制作窗口，也可以选择点击背包合成锤时优先打开哪个界面。

### English (machine translation)

- The JEI item catalog now appears on the right when you open a Magic Storage storage or crafting access. At a crafting access, click “+” on a JEI recipe card to return to Magic Storage with that exact recipe selected, even when the item has multiple recipes.
- Magic Storage integration is on by default. When Magic Storage is enabled, you can turn off the sidebar and recipe selection under “JEI Magic Storage integration.”
- To use Terraria’s vanilla crafting overview, turn off “Show JEI in the vanilla crafting overview” in JEI client settings. If you use the crafting window from 1.4.5 + QOL Fixes, you can also choose which interface the inventory crafting hammer opens first.

## JEI 0.1.107

### 简体中文

- 悬停物品时，按 U 查用途、按 R 查来源，每次按下只查询一次。按住不会重复打开页面，松开后可以再次查询。
- 查询铁锭等可合成材料的来源时，优先显示合成配方。钓鱼匣子不会列为基础合成材料，在匣子的用途页仍可查看开匣掉落。

### English (machine translation)

- Hover over an item and press U for uses or R for sources. Each press opens one lookup. Holding the key no longer repeats it, and releasing it lets you search again.
- Looking up the source of a craftable material such as an iron bar now prioritizes its crafting recipe. Fishing crates are excluded from base crafting ingredients. You can still view a crate’s contents on its uses page.

## JEI 0.1.106

### 简体中文

- 输入 # 可浏览物品分类和配方组。输入 #acc 或 #配饰 可缩小范围，滚轮浏览，点击或按 Tab 补全。候选名称跟随游戏语言，模组配方组也会显示作者提供的译名。
- @ 模组列表会自动显示模组图标。按 Tab 补全时使用模组内部名称，切换语言后也能沿用同一条搜索。
- 拼音搜索支持更多多音字读音，例如输入 chongzhu 可以找到“重铸”。
- 修复同一物品同时出现在工作台、配方页或书签中时，图标可能向左偏出格子的问题，也修复了桶类物品的图标错位。
- 新增客户端设置「在原生背包中禁用书签快捷键」，默认开启。需要在原生背包里按 A 添加或取消书签时，可关闭此项。JEI 界面内仍可照常使用书签快捷键。

### English (machine translation)

- Type # to browse item categories and recipe groups. Type #acc to narrow the list, scroll to browse, then click or press Tab to complete. Names follow the game language, including translations supplied by other mods.
- The @ list now shows each mod’s icon. Tab completes the mod’s internal name so the same search works across languages.
- Pinyin search now recognizes more readings of Chinese characters. For example, chongzhu now finds “重铸”.
- Fixed item icons shifting left when the same item appeared at a crafting station, on a recipe page, or in bookmarks. Bucket icons also stay inside their slots.
- A new client setting disables the bookmark hotkey in the vanilla inventory by default. Turn it off to add or remove bookmarks there with A. The hotkey still works inside JEI.

## JEI 0.1.97

### 简体中文

- 修复了部分物品图标偏移、超出格子的问题。图标首次显示和再次显示时都会在格内居中。
- 修复了反复收藏或取消收藏物品、配方时可能导致闪退的几种情况，包括配方刷新后当前页变空的情况。

### English (machine translation)

- Item icons now stay centered within their slots, both the first time they appear and when shown again.
- Fixed several cases where repeatedly adding or removing favorite items or recipes could cause a crash, including when refreshing recipes left the current page empty.

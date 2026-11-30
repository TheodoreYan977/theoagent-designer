# X/Y 轴锁定按钮 / 标尺 / 图层组 / 设置快捷键 实施计划（确认版）

> 基线：main @ ccad0cf（designer.html 1863 行）。行号基于该版本。
> 交付方式：4 个 PR 依次做，每个 PR 独立 worktree → 冒烟测试 → 提 PR → 合并后再开下一个。

## 0. 交付顺序

| PR | 内容 | 说明 |
|---|---|---|
| PR1 | X/Y 轴锁定按钮（水平/垂直移动对齐） | 属性面板 X/Y 旁两把锁；拖动时按元素锁生效 |
| PR2 | 标尺 + 参考线（右侧栏开关） | 纯视图叠加层，不动数据模型 |
| PR3 | 图层建组 + 组复制 | 组模型、图层面板树、组复制生成新组 |
| PR4 | 设置齿轮 + 快捷键自定义 | 独立模块；localStorage + settings.json，可导出/导入 |

## 1. 现状摸底

已有：
- 多选：Shift+点击加选（L624 → toggleSelect L690）、Shift+拖空白框选（L1766）、对齐工具栏（L181-191，alignSel L529）。
- 拖拽吸附：始终开启，5px，只吸附页面水平中轴 + 其它元素左/中/右、上/中/下（snapDelta L509、showGuides L517、onPointerDown L631-651）。
- 组合：`el.group` 已存在；Ctrl+G / Ctrl+Shift+G（groupSel L1755、ungroupSel L1761）；点组全选（select L681）；拖动整组移动。
- 剪贴板：copySel / pasteClip / duplicateSel（L1744-1754）。
- tab 复制按钮与关闭键仅当前页显示（L21-24，已落地）。

缺口：
- 元素无轴锁定：拖拽始终两轴自由（Shift+点元素目前是切换选中，不拖动；Shift 不用于轴锁定）。
- 无标尺/参考线。
- 无图层组行/组名/折叠；组复制副本沿用旧 group id（会粘回原组）；多选无整体边框；组不支持整体缩放；页面复制未重映射 group id。
- 无设置面板；快捷键硬编码（keydown L1793-1806）；无本地设置存储。

## 2. PR1：X / Y 轴锁定按钮（水平/垂直移动对齐）

### 交互
- 属性面板位置行的 X、Y 标签右侧各一个锁按钮：🔓 未锁 / 🔒 已锁，点击切换（按下即锁定，再按解除）；状态随元素保存在 template.json，可撤销。
- 锁 X（锁定 x 坐标）→ 拖动时 x 不变、只能上下移动；锁 Y → y 不变、只能左右移动；两把锁都按下 → 位置固定（等同不能拖）。
- 锁定是元素级字段（el.lockX / el.lockY）：多选时每个元素按自己的锁移动，组成员各自生效。
- 锁定轴不参与吸附、不显示该轴参考线；自由轴吸附与参考线照旧（5px）。
- X/Y 数字输入框不受锁影响，仍可直接改坐标。

### 实现点
- populatePanel（L884-887）：X/Y 两个 row 的 label 内插入 axisLockBtn(el, 'x'/'y')；新增 axisLockBtn / toggleAxisLock 函数（toggle 后 snapshot + populatePanel 重绘按钮态）。
- onPointerDown（L622）move 内：吸附前判断 prim.el.lockX / lockY 跳过对应轴；starts.forEach 中 `st.el.x = st.x + (st.el.lockX ? 0 : dx)`、`st.el.y = st.y + (st.el.lockY ? 0 : dy)`。
- 不改 Shift 多选/框选，不改 startResize / startRotate 的 Shift 语义。
- README「编辑元素」一节补充 X/Y 锁说明。

### 验收（puppeteer 冒烟）
1. 锁 X 后横竖拖：x 完全不变、y 跟随。
2. 锁 Y 后横竖拖：y 完全不变、x 跟随。
3. 两把锁都按下：拖动位置不变。
4. 再按一次解锁：两轴自由。
5. 锁定轴不出现对应参考线；自由轴吸附正常。
6. 撤销/重做正常；无 JS 报错。

## 3. PR2：标尺 + 参考线

### 交互
- 右侧栏（#layers 顶部）加「视图」区：标尺开关（checkbox/switch）；状态存 localStorage（dsh-ruler），刷新保留。
- 打开后：页面上沿、左沿出现刻度尺（20px 宽，贴着页面：宽度/高度 = 页面渲染尺寸），原点 = 页面左上角；主刻度每 100px 带数字，次刻度 10px；随缩放/平移/换页/窗口尺寸重算。
- 缩放（Ctrl+滚轮）与平移（拖空白）时刻度与页面坐标一致。
- 参考线：从标尺按住拖到画布生成参考线；拖动可移动；拖回标尺或双击删除；侧栏「清除参考线」；存 localStorage，不写 template.json。
- 标尺关闭时参考线隐藏；导出 PNG 不含标尺/参考线。

### 实现点
- #canvas 加 position:relative；新增 #ruler-h / #ruler-v 两个 canvas（devicePixelRatio 适配，绝对定位贴在页面上沿/左沿：横尺 y=stageTop-20、宽=stageW；竖尺 x=stageLeft-20、高=stageH），drawRulers() 在 render()、applyPan()、init 后调用。
- 坐标系：stage rect 与 canvas rect 差 + scale()（L359）；板内坐标 = (client - stageLeft) / s。
- 侧栏开关用独立 div（避免 render 重建丢状态），事件绑定 + localStorage。
- 参考线用 #stage 内 #guides 绝对定位 div 层（随页面缩放/平移），initGuides() 集中处理拖出/移动/删除。

### 验收
1. 开关切换显示/隐藏；刷新后状态保持。
2. 100% / 50% / 200% 下刻度与页面像素对齐（采样断言 ±1px）。
3. 平移/缩放后刻度跟随，无错位。
4. 参考线拖出位置=刻度读值；可移动；可清除；刷新保留。
5. 导出 PNG 不含标尺/参考线；无 JS 报错。

## 4. PR3：图层建组 + 组复制

### 4.1 数据模型
- 新增 `page.groups = [{id, name, collapsed}]`；元素继续用 `el.group` 引用组 id（旧模板无 groups 时按元素上的 group 自动补建「组 N」）。
- 组成员在 `page.elements` 中保持**连续块**；建组/粘贴/图层拖拽维护连续性，渲染顺序不变。
- render.mjs / server.mjs 不改（组只是元数据）。
- dupPage（页面复制）：remap group id（新组 id、新元素 id），页面内成员关系保持。

### 4.2 图层面板
- renderLayers 改树：组行（▸/▾ 折叠、图标、名称、成员数、眼睛/锁）+ 子层缩进；组行点击=选中整组；双击重命名组；组行拖拽=整块移动；子层拖拽限制在组内。
- 现有 layerDragStart / layerDrop（L460-474）扩展为「拖到组内/组外」；空组自动清理。

### 4.3 组操作
- 建组（Ctrl+G）：选中 ≥2 个元素 → 新建 group（名称「组 N」），成员移到最上层连续块，选中整组。
- 解组（Ctrl+Shift+G）：删除 group 记录，元素保留。
- 组复制：Ctrl+C 选中组 → 剪贴板记录 {kind:'group', name, elements}；Ctrl+V → 新组（新 id、名称「<原名> 副本」、成员新 id、相对位置不变、整体 +16/+16、插到最上层连续块）并选中；原组不变。非组多选仍逐元素粘贴。
- Ctrl+D 复用；Delete 删整组；组行眼睛/锁作用于全体成员。
- 撤销/重做：snapshot 已克隆 template，groups 自动纳入。

### 4.4 组的选择与移动
- 多选/组显示 union 虚线边框（renderSelection 扩展 selectedIds.length>1）；拖动整组移动（已有）；**v1 不做组缩放**。
- 对齐按钮对组有效（alignSel 已按 selectedEls 计算）；点击组内元素仍选中整组。

### 4.5 验收
1. 选中 2 个 → Ctrl+G → 组行 + 子层出现；点组行全选；拖动整体移动。
2. Ctrl+C / Ctrl+V 组 → 新组（新 id、名称「组 N 副本」、+16/+16、相对位置与样式一致）；原组不变；可重复粘贴。
3. 组内增删后计数正确；解组后组行消失、元素保留。
4. 旧模板（无 groups）加载正常；保存/刷新后组保留；导出 PNG 正常。
5. 页面复制后组 id 不冲突、成员关系正确。
6. 无 JS 报错；撤销/重做覆盖建组/粘贴/解组。

## 5. PR4：设置齿轮 + 快捷键自定义

### 5.1 入口与面板
- footer #socialbar 右侧（Discord 图标右边）加 ⚙ 按钮；打开 `#settings-modal`：左侧模块导航 + 右侧内容；模块化注册 `SETTINGS_MODULES`（v1 只有「快捷键」，预留「通用/关于」）。
- 样式与现有 modal 一致（z-index 150）。

### 5.2 快捷键模块
- 动作注册表 ACTION_DEFS：撤销/重做/复制/粘贴/重复/组合/解组/删除（映射现有行为）。
- 表格行：动作名 / 当前快捷键 / 录制 / 清除 / 恢复默认。
- 录制：按下组合键 → 校验（需含 Ctrl/Alt/Meta 或 F 键；拒绝裸字母与浏览器保留键如 Ctrl+W/T/N）→ 冲突检测（被占用则提示，可确认覆盖）→ 保存刷新。
- 清除：动作置空（显示「未设置」）；恢复默认：逐项/全部。
- 键盘分发重写：comboOf(e) → 查表 → runAction，替换 L1793-1806 硬编码。

### 5.3 持久化与移植
- 本机：localStorage（dsh-shortcuts-v1）即时生效。
- 同时写入项目根目录 `settings.json`（新增 GET/PUT /api/settings；文件加入 .gitignore），随项目文件夹一起打包即可迁移到新电脑。
- 设置面板提供「导出设置」「导入设置」JSON 文件按钮：导入后立即生效并写回 localStorage + settings.json。
- 读取优先级：启动时先读 settings.json（存在则以此为准并覆盖 localStorage）；服务不可用时退回 localStorage。
- 说明：模板库仍是 `templates/<name>.json`；settings.json 放根目录（避免污染模板列表）。若希望和模板同包，打包时把 settings.json 一起带上即可。

### 5.4 验收
1. ⚙ 打开设置；快捷键列表显示当前绑定。
2. 录制 Ctrl+Alt+1 绑定「撤销」→ 生效、旧 Ctrl+Z 失效；刷新/重启服务后保留。
3. 清除「复制」→ Ctrl+C 不再复制，显示「未设置」。
4. 录制浏览器保留键被拒绝并提示；与其它动作冲突时提示。
5. 恢复默认生效；导出 JSON 可再导入还原。
6. 无 JS 报错。

## 6. 交付方式
- 每个 PR 从最新 main 建 worktree；只改 designer.html（+README；PR2/PR4 可能改 server.mjs 增加 settings 接口）。
- 不碰主仓库未提交改动（D image-resize-fix-plan.md）。
- 测试：puppeteer 冒烟（临时端口 + 备份/恢复 template.json、sample.json、templates/、settings.json），全绿再提 PR。
- 计划文件随 PR1 提交。
- PR 提好后等你「合并」指令再合。

## 7. 风险
- 轴锁定是元素级持久字段（lockX/lockY）：复制/粘贴、页面复制会带走（预期行为）；导出渲染忽略该字段。
- 组块连续性：粘贴/图层拖拽/页面复制三处都要重排，漏一处 z-order 会乱。
- 快捷键录制与浏览器保留键冲突 → 黑名单 + 提示。
- 标尺坐标依赖 scale()/stage 布局，按 rect 计算，别用常量。
- 参考线拖拽与画布平移事件冲突，需要 pointer capture 和层级控制。
- settings.json 与 localStorage 双写：启动时以文件为准，避免静默分叉。

## 8. 已确认决策（2026-11-30）
1. 拆成 4 个 PR，PR4（设置/快捷键）独立。
2. 不做 Shift 轴锁定；改为元素编辑页 X/Y 右侧两个锁定按钮（按下为锁定、再按解除，对应红色框选位置）。
3. 标尺包含参考线（拖出/移动/清除）。
4. 组 v1 只支持整体移动，不做组缩放。
5. 快捷键：localStorage 本机即时生效 + 项目根 settings.json 文件（可随文件夹打包移植）+ 设置面板导出/导入。

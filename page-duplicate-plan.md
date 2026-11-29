# 页面复制功能 设计与实施计划

> 状态：已确认（2026-11-29），已按本计划实现
> 分支：`feature/page-duplicate`（基于 origin/main=a4623c0）
> 改动范围：`designer.html` + `README.md`；不改 `server.mjs` / `render.mjs`，无新依赖。

## 1. 目标

在标签页上支持「复制页面」：得到一张版式一致的新页面，可独立编辑内容，不影响原页。

## 2. 语义决策（已确认：独立内容副本）

- 页面结构、元素、尺寸、背景、`kind` 全部深拷贝。
- **非全局占位符**：派生新 key（如 `{title_zh}` → `{title_zh_copy_2}`），并复制内容值、备注、类型。
  - 副本与原页内容互相独立：改副本文字不影响原页，反之亦然。
- **全局占位符**（`template.globalKeys`，当前为 logo/book/issue_number/title_en/title_zh）：保持原 key 共享。
  - 全局语义本来就是「所有页面共用一份内容」，复制不应破坏。
- 理由：若沿用原 key，副本里改一个字会同时改掉原页——这是页面复制最常见的误用；独立 key 是唯一能让「复制页面」真正可用的做法。

## 3. 交互设计

- 每个标签页在名称右侧、删除 `×` 左侧增加一个 `⧉` 复制按钮（`title="复制页面"`）。
- **可见性（用户确认）**：`⧉` 与 `×` 都只在「当前编辑页」的标签上显示；其它标签不显示。实现上两个按钮都渲染，用 `.tab .del,.tab .dup` 默认隐藏、`.tab.active .del,.tab.active .dup` 显示来控制。
- 点击后：
  - 新页面插入到源页之后（保持标签顺序直觉）；
  - 名称 `源名称 副本`；已存在则 `源名称 副本 2`、`副本 3`……；
  - 自动切到新页面；toast「已复制页面：<名称>」。
- 不弹确认框（操作可撤销，且非破坏性）。
- 复制后的页面仍可双击重命名、`×` 删除。

## 4. 数据与算法

### 4.1 新页面

- `id`：`page-<base36 时间>-<4 位随机>`，循环校验不与现有页 id 冲突。
- `name`：`uniquePageName(src.name + ' 副本')`（冲突递增「副本 2」「副本 3」）。
- `kind` / `width` / `height` / `background` / `elements` / `placeholders` / `order`：深拷贝（`clone()`）。
- 元素 `id`：逐个重新生成 `el-<base36>-<4 位随机>`（保持全局唯一），其余字段原样。

### 4.2 占位符派生（独立副本模式）

1. 源页使用的 key 集合 = `elementPlaceholderKeys(src)` ∪ `src.placeholders` ∪ `src.order`。
2. 其中属于 `globalKeys` 的 key 不派生（保持共享）。
3. 其余 key 生成新 key：
   - `base = key.replace(/_copy_\d+$/, '')`；
   - 候选 `base_copy_2`（用户指定格式，如 `title_zh_copy_2`），冲突则 `base_copy_3`、`base_copy_4`……；
   - 冲突检测集合 = 所有页的 `placeholders` / `order` / 元素引用 ∪ `globalKeys` ∪ `template.placeholders` ∪ `template.phTypes` ∪ `Object.keys(sample)`。
4. 替换副本内的引用：`content` / `src` 中的 `{oldKey}` → `{newKey}`（一次 map 替换，避免链式二次替换）。
5. 同步字段：
   - `page.placeholders`、`page.order` 按 map 改名；
   - `template.placeholders['{newKey}']` = 原备注（若存在）；
   - `template.phTypes[newKey]` = 原类型（缺失时用复制前 `inferPhTypes()` 的结果兜底）；
   - `sample[newKey]` = `sample[oldKey]`（含空串；`undefined` 不创建）。
6. 全局 key：注册表、类型、内容都不动。

### 4.3 落地

- `template.pages.splice(srcIndex + 1, 0, newPage)`；
- `activeId = newPage.id; clearSel();`
- `snapshot('page:dup:' + src.id, true)`；
- `buildTabs(); render(); populatePanel(null); renderContentPanel();`

## 5. 代码改动点（designer.html 单文件）

| 位置 | 改动 |
|---|---|
| L21–24（CSS） | `.tab .del,.tab .dup` 默认隐藏；`.tab.active .del,.tab.active .dup` 显示；`.dup:hover` 用 `--moss` 高亮 |
| L1194 `buildTabs()` | 标签内 `.del` 前加 `<span class="dup" onclick="event.stopPropagation();dupPage('id')" title="复制页面">⧉</span>` |
| L1250 附近 | 新增 `pageUsedKeys`、`allPlaceholderKeys`、`uniquePageName`、`uniquePageId`、`uniqueElId`、`copyKeyName`、`replacePhTokens`、`dupPage` |
| README.md | 「新建页面」一节补 ⧉ 复制说明与可见性规则 |

## 6. 撤销 / 边界

- **撤销**：`snapshot` 保存整个 `template`；撤销后页面与注册表回滚。`sample` 不在历史里，因此派生出的新 key 会残留（孤儿 key，不被任何页面引用，不显示、不影响导出；保存时写入 sample.json，轻微冗余）。默认不清理；如需清理可后续加。
- **单页模板**也能复制（复制不减少页面，无「至少保留一页」限制）。
- **旧模板缺 `page.order`**：`pagePlaceholderKeys()` 已有兜底，复制复用同一逻辑。
- **图片元素**：`src` 可能是 `uploads/…`、dataURL 或 `{key}`；只替换 `{oldKey}` 形式，其余原样。
- **名称**：不强制全库唯一；复制时自动避开重名。
- **全局占位符**：复制后仍跨页共享，这是「全局」的定义，不是 bug。

## 7. 验证清单

1. 复制「封面」→ 标签出现「封面 副本」，紧随原页后并自动激活；尺寸/背景/元素位置一致。
2. 改副本文字 → 原页不变；改原页文字 → 副本不变。
3. 全局占位符（如 `{title_zh}`）在副本与原页保持同一值。
4. 复制「图文笔记」（大量非全局 key）→ 副本 key 为 `header_copy_2` 等，内容已复制。
5. 撤销 → 副本消失；重做 → 副本恢复。
6. 保存当前设置 → 刷新 → 副本及独立内容仍在。
7. 导出 PNG → 结果包含副本页。
8. 复制含图片占位符的页面（如 `{image_cover}` 非全局）→ 副本用 `{image_cover_copy_2}`，图片正常显示。
9. 连续复制两次 → 名称「副本」「副本 2」，key 不冲突。
10. `node --check` 提取脚本语法通过；`server.mjs` 无改动。

## 8. 已确认决策（m01196，2026-11-29）

1. 独立内容副本（非全局 key 派生，全局 key 共享）。
2. 触发方式：标签页 `⧉` 按钮；`⧉` 与 `×` 均只在当前编辑页的标签上显示。
3. 副本命名「封面 副本 / 封面 副本 2」。
4. 派生 key 用 `_copy_2`（如 `title_zh_copy_2`），冲突递增到 `_copy_3`、`_copy_4`。

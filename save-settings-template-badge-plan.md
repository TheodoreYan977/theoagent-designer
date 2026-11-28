# 右上角「保存当前设置」+ 对齐栏「当前模板」说明 —— 调整计划

> 分支：`feature/save-settings-and-template-badge`（基于 `origin/main` = 83798f9）。
> 仅改前端 `designer.html`；服务端已有 `/api/template`、`/api/sample`、`/api/templates` 接口，无需改 `server.mjs`。

## 1. 现状（代码事实）

- **数据三份**：
  - `template.json`：当前设计（版式），初始化时 `/api/template` 读入。
  - `sample.json`：内容值（占位符 → 文字/图片），初始化时 `/api/sample` 读入。
  - `templates/<name>.json`：模板库，`saveAsTemplate()` 存、`loadTemplate(name)` 读。
- **顶栏按钮**（`designer.html` 第 154–158 行）：撤销 / 重做 / 模板库 / **保存模板**（`save()` → 只写 `template.json`）/ 导出 PNG。
- **对齐栏**（`#optionbar`，第 160–169 行）：`对齐` + 6 个对齐按钮 + `⌖` 复位视图；整条是左对齐的 flex。
- **没有“当前模板”概念**：`loadTemplate()` 只是把 `template` 换成库模板，UI 不知道正在编辑哪个模板。

## 2. 需求拆解

1. **右上角新增「保存当前设置」按钮**：保存当前状态（见 3.2 的具体范围）。
2. **对齐操作栏中间新增「当前模板」说明**：当用户编辑的是模板库里的某个模板文件时，显示它的名称。

## 3. 方案

### 3.1 记录「当前模板」

新增全局状态与徽标：

```js
let currentTemplateName = null;   // null = 默认 template.json；否则为模板库里的名字

function updateTplBadge() {
  const b = $('tpl-badge');
  if (!b) return;
  if (currentTemplateName) {
    b.classList.add('show');
    $('tpl-badge-name').textContent = currentTemplateName;
  } else {
    b.classList.remove('show');
  }
}
```

写入时机：
- `loadTemplate(name)` 成功后：`currentTemplateName = name; updateTplBadge();`
- `saveAsTemplate()` 成功后：`currentTemplateName = name; updateTplBadge();`
- `init()` 读入 `template.json` 后：`currentTemplateName = t.name || null; updateTplBadge();`（见 3.2 的持久化）
- `save()` / `saveCurrentSettings()` 时把 `template.name = currentTemplateName` 一起写回，刷新后能恢复。

### 3.2 右上角「保存当前设置」

新增按钮（放在「保存模板」旁边）：

```html
<button class="tool" onclick="saveCurrentSettings()">保存当前设置</button>
```

`saveCurrentSettings()` 做三件事（**默认方案，待你确认**）：

```js
async function saveCurrentSettings() {
  try {
    if (currentTemplateName) template.name = currentTemplateName;
    // 1) 版式写到 template.json（保证刷新/重开不丢）
    await fetch('/api/template', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(template) });
    // 2) 内容值写到 sample.json
    await fetch('/api/sample', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(sample) });
    // 3) 如果当前是模板库里的模板，同步覆盖那一份
    if (currentTemplateName) {
      await fetch('/api/templates?name=' + encodeURIComponent(currentTemplateName), { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(template) });
    }
    toast('已保存当前设置');
  } catch (e) { toast('保存失败：连不上服务'); }
}
```

> 「保存模板」保持原样（只写 `template.json`），「保存当前设置」= 布局 + 内容 + 当前模板一并落盘。

### 3.3 对齐栏中间的「当前模板」徽标

结构（加在 `#optionbar` 末尾）：

```html
<span id="tpl-badge" title="当前正在编辑的模板">
  <span class="dot"></span><span id="tpl-badge-name"></span>
</span>
```

样式（`#optionbar` 加 `position:relative`，徽标绝对居中，不挤动对齐按钮）：

```css
#optionbar{position:relative;}
#tpl-badge{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);
  display:none;align-items:center;gap:6px;padding:3px 10px;border:1px solid var(--line);
  border-radius:999px;background:#1c1c1c;color:var(--ink);font-size:12px;white-space:nowrap;}
#tpl-badge.show{display:inline-flex;}
#tpl-badge .dot{width:6px;height:6px;border-radius:50%;background:var(--moss);}
```

效果：左侧对齐按钮不动，中间显示「● 当前模板：<名字>」；没有加载模板库模板时隐藏（或按确认结果显示默认文案）。

## 4. 已确认方案

1. 「保存当前设置」= 布局 `template.json` + 内容 `sample.json` +（若在模板库里）同步该模板文件。
2. 默认 `template.json` 时，徽标显示「默认模板（template.json）」。
3. 记住当前模板：把 `template.name` 写进 `template.json`，初始化时读回。

## 5. 验证清单

1. 顶栏出现「保存当前设置」，点击后 `template.json`、`sample.json` 都被更新，toast 正常。
2. 从「模板库」打开模板 X → 对齐栏中间出现「当前模板：X」；点「保存当前设置」→ `templates/X.json` 同步更新。
3. 刷新页面 → 徽标仍显示 X（若确认 3-A）。
4. 未加载模板库模板时，按确认结果隐藏或显示默认文案。
5. 撤销/重做、导出 PNG、模板库原有功能不受影响。
6. 窄窗口下徽标不与对齐按钮重叠（必要时加媒体查询）。

## 6. 实施步骤

1. 改 `designer.html`：顶栏按钮、`#optionbar` 结构与样式、`currentTemplateName` + `updateTplBadge()`、`saveCurrentSettings()`。
2. 在 `loadTemplate`/`saveAsTemplate`/`init`/`save` 里补当前模板跟踪与持久化。
3. 本地起服务验证第 5 节。
4. 提交并推送 `feature/save-settings-and-template-badge`，建 PR。

---
description: "@dragcraft/designer 的 Standard 主题、结构层、主题契约与国际化入口。"
---

# 样式与国际化

Designer 只提供一套完整 Standard 工作台主题：

```ts
import '@dragcraft/designer/standard.css'
import { createI18n, useI18n } from '@dragcraft/designer'
```

| 入口 | 用途 |
| --- | --- |
| `@dragcraft/designer/standard.css` | 加载结构 CSS、Standard token 和完整视觉 recipe。 |
| `@dragcraft/designer/structure.css` | 完全自定义视觉时只加载必要结构层。 |
| `@dragcraft/designer/theme-contract.json` | 查找公开 token 与 component/part/state hook。 |
| `@dragcraft/designer/css-custom-data.json` | 为 CSS 编辑器提供公开自定义属性数据。 |
| `createI18n()`、`useI18n()` | 创建和读取工作台消息上下文。 |

主题只控制工作台，不负责画布内业务物料。常规品牌定制优先覆盖 token；只有 token 无法表达时才使用公开 data hook。不要依赖私有 `.dc-*` selector、`!important` 或零 specificity 技巧。

## 自定义属性面板的分组标记

Standard 主题在属性面板的分组标题前显示一条圆角竖条，颜色跟随 `--dc-color-accent`。可以在 `standard.css` 之后加载宿主样式，单独调整标记的颜色、尺寸和圆角。

```css
[data-dc-component="property-panel"] [data-dc-component="form-section"] > [data-dc-part="header"] > [data-dc-part="title"]::before {
  background-color: #0f766e;
  inline-size: 4px;
  block-size: 14px;
  border-radius: 2px;
}
```

在同一规则中设置 `display: none` 可以隐藏竖条和它占用的间距。只加载 `structure.css` 时，宿主可通过同一个选择器自行绘制标记。

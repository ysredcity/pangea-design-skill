---
name: pangea-shared-action-link
description: "通用共享组件 ActionLink：外观与 a-link 一致、可用键盘操作的文字操作。用于表格操作列、卡片右上角“更多”、区块标题旁“查看全部”等点击后触发动作的文字链接。补上 role=button、tabindex=0，并让回车、空格触发 click。解决 a-link 无 href 时不在 Tab 顺序里、键盘到不了的问题（质量门禁 G7）。"
user-invocable: true
meta:
  id: action-link
  kind: shared-component
  title: 可键盘操作的文字操作 ActionLink
  status: stable
  whenToUse: [表格操作列的查看/编辑/删除, 卡片右上角更多, 区块标题旁的查看全部, 任何点击后触发动作而不是跳转地址的文字链接]
  whenNotToUse: [真正跳转地址的链接→直接用带href的a-link, 需要按钮外观→a-button]
  keyStructure: [a-link外观, role=button, tabindex=0, 回车空格触发click, 可选icon插槽]
  variants: [默认, status=danger, 带图标]
  composeWith: [a-table, a-card, a-space]
  composeBoundary: [只负责键盘可达与触发, 样式与a-link完全一致不另做覆盖, 点击逻辑由使用处的@click实现]
  pitfalls: [用a-link加@click做行内动作键盘到不了, 给href写#会和hash路由冲突, 为了键盘可达改成a-button会改变外观]
  source: src/components/ActionLink.vue
  tags: [可访问性, 键盘, 表格, 共享组件]
---
# 可键盘操作的文字操作 `ActionLink`
外观与 `<a-link>` 完全一致，多做一件事：**键盘能到达、能触发**。
## 为什么需要
`<a-link @click="...">` 渲染成不带 `href` 的 `<a>`，不在 Tab 顺序里。表格操作列、卡片上的文字操作如果只用它，键盘用户无法打开详情，也无法执行派发、关闭这类动作（质量门禁 [G7](../overview/quality-gates.md)）。这个问题来自一次真实走查，不是理论风险。
## 用法
与 `<a-link>` 相同，把标签名换掉即可；`status`、`@click`、`v-if`、`#icon` 插槽原样传入。
```vue
<script setup lang="ts">
import ActionLink from '@/components/ActionLink.vue';
</script>
<template>
  <a-table :columns="columns" :data="data">
    <template #actions="{ record }">
      <a-space :size="8">
        <ActionLink @click="openDetail(record)">查看</ActionLink>
        <ActionLink status="danger" @click="remove(record)">删除</ActionLink>
      </a-space>
    </template>
  </a-table>
</template>
```
## 行为
| 项 | 说明 |
|---|---|
| Tab | 可聚焦（`tabindex="0"`）；焦点环由脚手架 `arco-overrides.less` 的全局 `:focus-visible` 提供 |
| Enter / Space | 触发与鼠标点击相同的 `click`；空格不会带动页面滚动 |
| 语义 | `role="button"`，读屏按“按钮”朗读 |
| 外观 | 就是 `a-link`，颜色、字号、hover 不变 |
## 边界
- 真正跳转地址的链接直接用 `<a-link href="...">`，带 `href` 的 `<a>` 本身可聚焦，不需要本组件。hash 路由下不要写 `href="#"`。
- 需要按钮外观（有边框、底色）时用 `a-button`，也天然可键盘操作。
- 主题的链接文字使用主色（对比度约 2.88:1）是盘古3.0 的既定设计，不属于本组件要解决的问题。

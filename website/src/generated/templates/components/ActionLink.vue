<script setup lang="ts">
/**
 * ActionLink —— 可键盘操作的文字操作（通用组件）
 * ------------------------------------------------------------------
 * 外观与 `<a-link>` 完全一致，用于表格操作列、卡片右上角“更多”、区块标题旁的
 * “查看全部”等**点击后触发动作**的文字链接。
 *
 * 为什么不直接用 `<a-link @click>`：它渲染成不带 `href` 的 `<a>`，不在 Tab 顺序里，
 * 键盘用户到不了（质量门禁 G7）。本组件补上 `role="button"`、`tabindex="0"`，
 * 并让回车、空格触发与鼠标点击相同的 click。
 *
 * 用法：与 `<a-link>` 相同，`status`、`@click`、`v-if`、图标插槽原样传入。
 * 真正跳转地址的链接请直接用 `<a-link href="...">`（带 href 本身可聚焦）。
 */
function onKeyActivate(e: KeyboardEvent) {
  (e.currentTarget as HTMLElement).click();
}
</script>

<template>
  <a-link
    role="button"
    tabindex="0"
    @keydown.enter.prevent="onKeyActivate"
    @keydown.space.prevent="onKeyActivate"
  >
    <template v-if="$slots.icon" #icon><slot name="icon" /></template>
    <slot />
  </a-link>
</template>

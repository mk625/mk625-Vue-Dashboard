# Reflow Detection Workflow (mk-dashboard)

Detect forced reflows, layout thrashing, and layout-triggering patterns in **mk-dashboard** (Vue 3).

## Scope
- `<script>` / `<script setup>` in `src/**/*.vue`
- `.js` under `src/js/`
- Event handlers: scroll, resize, mousemove, input, animation / `requestAnimationFrame` loops
- Direct DOM APIs on `ref` / `el` (including libraries that measure layout)

## High Impact Patterns
- Layout reads after DOM writes in the same tick/block: `offsetWidth`, `offsetHeight`, `clientWidth`, `scrollTop`, `getBoundingClientRect()`, `getComputedStyle()`, etc.
- READ → WRITE → READ → WRITE cycles in one function or loop
- Layout reads in loops or unthrottled scroll/resize/mousemove handlers
- Measuring layout in `watch` / `watchEffect` without batching when the effect also mutates DOM/styles

## DOM Writes That Invalidate Layout
`el.style.*`, `classList`, `className`, Vue class/style bindings that change geometry, `innerHTML`, `appendChild`, `removeChild`, toggling `v-if` on large subtrees followed by immediate measure

## Rules & Best Practices
- Explain WHY reflow happens; separate CONFIRMED vs POTENTIAL
- Prefer: batch reads then writes; `requestAnimationFrame` for writes; throttle/debounce scroll/resize
- Prefer Vue reactivity and CSS (transitions, utilities) over manual measure/mutate loops
- Note Vue-specific patterns: measuring in `onMounted` immediately after large `v-for` updates; sync layout work inside `nextTick` chains

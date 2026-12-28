# UPFlex — uview-plus (Vue 3 / uni-app) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `u-flex` (usable as `<up-flex>`) — a general flexbox container SFC — in the uview-plus (Vue 3 / uni-app) source library, matching the shared cross-platform contract.

**Architecture:** Mirror the existing `u-row` component 1:1 in structure — a `flex.js` defaults object, a `props.js` `defineMixin` that registers defaults via `registerComponentProps`, and a `u-flex.vue` SFC (`mixins: [mpMixin, mixin, props]`) that maps props to inline flex style in a computed. Auto-registered by the `index.js` `import.meta.glob('./components/u-*/u-*.vue')` — no manual registration. Does NOT touch `u-row`/`u-col`. No `glass` prop on uni (no-op means the prop simply doesn't exist here; parity is at the layout-prop level).

**Tech Stack:** Vue 3 SFC (uni-app / uni_modules), plain JS. No build/test toolchain inside the package (consumed by HBuilderX/uni-app).

**Spec:** `docs/superpowers/specs/2026-09-26-upflex-cross-platform-design.md`

## Global Constraints

- Prerequisite: `contracts/up-flex.contract.json` already exists (RN plan Task 1). Mirror its values.
- Working dir: `D:\Repos\xyito\ultra-ui\uview-plus\src\uni_modules\uview-plus` (inside the `uview-plus` submodule — its own git repo, branch `4.x`).
- Contract defaults (verbatim): `direction="row"`, `justify="flex-start"`, `align="stretch"`, `wrap=false`, `gap=0`.
- `direction` enum: `row | column | row-reverse | column-reverse`. `justify`: `flex-start | flex-end | center | space-between | space-around | space-evenly` + aliases `start`→`flex-start`, `end`→`flex-end`. `align`: `flex-start | flex-end | center | stretch | baseline` (pass through).
- `gap` uses uview's `addUnit` → bare numbers get **px** (`addUnit(16)` → `"16px"`); this is uview's unit reality (differs from Taro's rpx doubling), documented and expected.
- **Verification reality:** this package has NO test/build script and the SFC only compiles inside a uni-app build. Automated check here is limited to a Node import assertion on the pure `flex.js` defaults (the contract-critical values). `props.js` + `u-flex.vue` are verified by strict structural parity with the proven `u-row` files + review. This is stated honestly; it is NOT compiled/rendered in this environment.
- `glass` is intentionally absent on uni-app (no-op platform); do not add a glass prop here.
- Do not modify `u-row`/`u-col` or any unrelated component.

## File Structure

- Prereq (exists): `contracts/up-flex.contract.json`
- Create: `components/u-flex/flex.js` (defaults object — the only automatically-checkable unit)
- Create: `components/u-flex/props.js` (`defineMixin`, mirrors `u-row/props.js`)
- Create: `components/u-flex/u-flex.vue` (SFC, mirrors `u-row/u-row.vue`)
- Modify: `libs/config/props.js` (add `'flex'` to the `componentKeys` array, after `'empty'`)
- No change needed to `index.js` (auto-globs `./components/u-*/u-*.vue`).

---

### Task 1: uview-plus `u-flex` component

**Files:** see File Structure above.

**Interfaces:**
- Consumes: `defineMixin` from `../../libs/vue`; `registerComponentProps` from `../../libs/config/props.js`; `addUnit`, `addStyle`, `deepMerge` from `../../libs/function/index`; `mpMixin`, `mixin` from `../../libs/mixin/*`.
- Produces: `<u-flex>` / `<up-flex>` with props `direction`, `justify`, `align`, `wrap`, `gap` (+ shared `customStyle`), emitting `click`.

- [ ] **Step 1: Create the defaults** — `components/u-flex/flex.js`

```js
export default {
    // flex
    flex: {
        direction: 'row',
        justify: 'flex-start',
        align: 'stretch',
        wrap: false,
        gap: 0
    }
}
```

- [ ] **Step 2: Assert the contract defaults (behavioral check of the one testable unit)**

Run (from the uview-plus package dir):
```bash
node --input-type=module -e "import('./components/u-flex/flex.js').then(m=>{const f=m.default.flex;if(f.direction!=='row'||f.justify!=='flex-start'||f.align!=='stretch'||f.wrap!==false||f.gap!==0)throw new Error('flex defaults drift');console.log('flex defaults ok')}).catch(e=>{console.error(e);process.exit(1)})"
```
Expected: prints `flex defaults ok`, exit 0.

- [ ] **Step 3: Create the props mixin** — `components/u-flex/props.js` (mirrors `u-row/props.js`)

```js
import { defineMixin } from '../../libs/vue'
import FlexDefaultProps from './flex'
import { registerComponentProps } from '../../libs/config/props.js'

const defProps = registerComponentProps(FlexDefaultProps)
export const props = defineMixin({
    props: {
        // 主轴方向 row/column/row-reverse/column-reverse
        direction: {
            type: String,
            default: () => defProps.flex.direction
        },
        // 主轴对齐 flex-start/flex-end/center/space-between/space-around/space-evenly（兼容 start/end）
        justify: {
            type: String,
            default: () => defProps.flex.justify
        },
        // 交叉轴对齐 flex-start/flex-end/center/stretch/baseline
        align: {
            type: String,
            default: () => defProps.flex.align
        },
        // 是否换行
        wrap: {
            type: Boolean,
            default: () => defProps.flex.wrap
        },
        // 子元素间距，单位任意
        gap: {
            type: [String, Number],
            default: () => defProps.flex.gap
        }
    }
})
```

- [ ] **Step 4: Create the SFC** — `components/u-flex/u-flex.vue` (mirrors `u-row/u-row.vue`)

```vue
<template>
	<view
	    class="u-flex"
	    :style="[flexStyle]"
	    @tap="clickHandler"
	>
		<slot />
	</view>
</template>

<script>
	import { props } from './props';
	import { mpMixin } from '../../libs/mixin/mpMixin';
	import { mixin } from '../../libs/mixin/mixin';
	import { addUnit, addStyle, deepMerge } from '../../libs/function/index';
	/**
	 * Flex 通用弹性布局容器
	 * @description 通用 flexbox 容器，跨端同名同默认，作为页面 view 的原生落点
	 * @property {String}			direction	主轴方向 row/column/row-reverse/column-reverse (默认 'row')
	 * @property {String}			justify		主轴对齐 (默认 'flex-start')
	 * @property {String}			align		交叉轴对齐 (默认 'stretch')
	 * @property {Boolean}			wrap		是否换行 (默认 false)
	 * @property {String | Number}	gap			子元素间距，单位任意 (默认 0)
	 * @property {Object}			customStyle	定义需要用到的外部样式
	 * @event {Function} click 组件被点击
	 * @example <up-flex direction="column" gap="16">...</up-flex>
	 */
	export default {
		name: "u-flex",
		mixins: [mpMixin, mixin, props],
		emits: ["click"],
		computed: {
			uJustify() {
				if (this.justify === 'start' || this.justify === 'end') return 'flex-' + this.justify
				return this.justify
			},
			flexStyle() {
				const style = {
					display: 'flex',
					flexDirection: this.direction,
					justifyContent: this.uJustify,
					alignItems: this.align,
					flexWrap: this.wrap ? 'wrap' : 'nowrap'
				}
				if (this.gap && Number(this.gap) !== 0) {
					style.gap = addUnit(this.gap)
				}
				return deepMerge(style, addStyle(this.customStyle))
			}
		},
		methods: {
			clickHandler() {
				this.$emit('click')
			}
		}
	}
</script>

<style lang="scss" scoped>
	.u-flex {
		display: flex;
	}
</style>
```

- [ ] **Step 5: Register the key** — in `libs/config/props.js`, add `'flex'` to the `componentKeys` array, immediately after `'empty',`:

```js
    'empty',
    'flex',
    'form',
```
(`registerComponentProps` would create the key lazily anyway, but the array is the canonical list of component keys and should include it.)

- [ ] **Step 6: Verify**

- Re-run the Step 2 defaults assertion → still `flex defaults ok`.
- Structural review checklist against `u-row` (there is no SFC compiler in this package):
  - `u-flex.vue` uses `mixins: [mpMixin, mixin, props]`, `emits: ["click"]`, a single `<view class="u-flex" :style="[flexStyle]" @tap="clickHandler"><slot /></view>` — same shape as `u-row.vue`.
  - `props.js` imports `FlexDefaultProps from './flex'` and calls `registerComponentProps(FlexDefaultProps)` — same shape as `u-row/props.js`.
  - `customStyle` is provided by the shared `mixin` (not declared in `props.js`), merged via `deepMerge(style, addStyle(this.customStyle))` — same as `u-row`.
- Confirm no change was needed in `index.js` (it auto-globs `./components/u-*/u-*.vue`).

- [ ] **Step 7: Commit** (inside the `uview-plus` submodule, scoped)

```bash
git add components/u-flex libs/config/props.js
git commit -m "feat(u-flex): add flexbox container component"
```
No `git push`, no `git add -A`/`git add .`, do not touch `u-row`/`u-col`.

---

## Notes

- Why no unit test: the uview-plus `uni_modules` package ships no test/build harness and its SFCs depend on the uni-app runtime; it is consumed by HBuilderX/uni-app. The contract-critical defaults ARE checked (Step 2 import of `flex.js`); the mapping logic (`uJustify`) is a line-for-line mirror of `u-row`'s proven `uJustify`. Full render verification happens when the component is built inside a uni-app project — out of scope here and stated as such.
- Next platform: `…-uview-plus4.md` (uni-app-x / uview-ultra, UTS + `.uvue`). It mirrors `up-image`'s `props.uts` + `image.uts` structure; same "no local render harness" reality.

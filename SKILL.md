---
name: vue-best-practices
description: MUST be used for all Vue.js tasks, including development, review, debugging and testing. Covers .vue files, Vue 3, Composition API, reusable composables, Pinia, Vue Router, Options API, Vue JSX/TSX, SSR and hydration, vue-tsc, Volar, Vite with Vue, Vitest, Vue Test Utils and Playwright for Vue apps.
license: MIT
metadata:
  author: github.com/vuejs-ai
  version: "19.1.0-integrated.1"
---

# Vue Best Practices Workflow

Use project conventions and the installed Vue version. Apply the relevant guidance below within the user's requested scope.

## Select focused guides

Match the requested work and the affected code. Read the linked guide for each applicable row before working on that concern. Resolve links relative to the Markdown file containing them. These guides are bundled with this skill.

| When the task involves | Read |
| --- | --- |
| Pinia stores, `defineStore`, store setup, actions or lost reactivity after destructuring | [Pinia](references/pinia/index.md) |
| Vue Router, navigation guards, redirects, route params, query changes or reused route components | [Vue Router](references/router/index.md) |
| Writing, reviewing or debugging Vue tests with Vitest, Vue Test Utils, mocks or Playwright | [Testing](references/testing/index.md) |
| Diagnosing Vue errors, warnings, stale renders, watcher timing, async failures or SSR hydration mismatches | [Debugging by symptom](references/debug/index.md) |
| Designing a reusable composable that accepts plain values, refs or getters, including `MaybeRefOrGetter` and `toValue` | [Adaptable composables](references/adaptable-composable/index.md) |
| Components using Options API, including `data()`, `methods`, lifecycle hooks and component `this` | [Options API](references/options-api/index.md) |
| Vue JSX or TSX, including render syntax and React-to-Vue JSX migration | [Vue JSX](references/jsx/index.md) |

Open only the detail pages matching the symptom or change. For the long debugging index, search by API or symptom first. A package in the dependency list alone does not trigger its guide. Ordinary SFC changes can proceed directly to the core workflow.

Combine guides when the problem crosses boundaries. For example, a failing component test with a missing Pinia injection calls for Testing and Pinia. Start with the failing behavior, then check the store setup. Reuse guidance already loaded for the task.

## Core Principles
- **Keep state predictable:** one source of truth, derive everything else.
- **Make data flow explicit:** Props down, Events up for most cases.
- **Decompose by responsibility:** keep each implementation focused and the contracts between implementations explicit.
- **Avoid unnecessary re-renders:** use computed properties and watchers wisely.
- **Readability counts:** write clear, self-documenting code.

## 1) Confirm architecture before coding (required)

- Default to Vue 3 + Composition API + `<script setup lang="ts">`. Follow the project's existing Options API or JSX requirements where applicable.

### 1.1 Must-read core references (required)

- Before implementing a Vue change, read and apply these core references:
  - [Reactivity](references/reactivity.md)
  - [Single-file components](references/sfc.md)
  - [Component data flow](references/component-data-flow.md)
  - [Composables](references/composables.md)
- Keep these references in active working context for the entire task, not only when a specific issue appears.

### 1.2 Plan component boundaries before coding (required)

For a non-trivial feature or structural refactor, sketch responsibilities, state owners, and the contracts that cross their boundaries. For local fixes, preserve existing boundaries unless they obstruct the change.

- Identify substantial UI responsibilities, stateful workflows, and DOM lifecycles in the affected feature. Sketch their owners, consumers, and the contracts needed for coordination.
- Judge cohesion by behavior that changes together or maintains a shared invariant. Being on the same page, reading the same data, or having only one consumer does not by itself justify one implementation.
- Let root/route components compose features and coordinate page behavior. Apply the same responsibility review inside feature components and composables; moving a whole feature to a child or a `useFeature()` function is not sufficient decomposition.
- Follow the project's layout and scale the design to the affected behavior. A local fix does not require a project-wide component map or new architectural layers.

## 2) Apply essential Vue foundations (required)

Use the core references from section `1.1` when implementing changes. For a focused explanation or diagnosis, read the references relevant to the question.

### Reactivity

- Must-read reference from `1.1`: [reactivity](references/reactivity.md)
- Keep source state minimal (`ref`/`reactive`), derive everything possible with `computed`.
- Use watchers for side effects if needed.
- Avoid recomputing expensive logic in templates.

### SFC structure and template safety

- Must-read reference from `1.1`: [sfc](references/sfc.md)
- Keep SFC sections in this order: `<script>` → `<template>` → `<style>`.
- Keep SFC responsibilities cohesive; use the boundary criteria below when splitting.
- Keep templates declarative; move branching/derivation to script.
- Apply Vue template safety rules (`v-html`, list rendering, conditional rendering choices).

### Choose useful boundaries

- Extract substantial, separable UI responsibilities and stateful workflows when doing so reduces the code a consumer or maintainer must understand. Single-use components and composables are valid; reuse is not a prerequisite. Keep the state and event handling needed by a UI responsibility with that UI.
- During a structural refactor, implement useful boundaries for the responsibilities identified above. Review what remains together as well as what was extracted. A small public API can hide an implementation that still needs decomposition.
- Treat file length, UI section count, and API size as review signals, not extraction thresholds. Keep a small cohesive production feature in one SFC when extra boundaries would not hide meaningful complexity.
- If a split adds extensive forwarding or mutual callbacks, first move local state and DOM behavior to their UI owner, then identify genuinely shared dependencies and their lifetime. Use explicit contracts or scoped context as appropriate. Merge only when the boundary has no useful responsibility to encapsulate, not merely to reduce wiring.
- Group inputs only when they form a cohesive concept. Passing a whole controller, grouping unrelated handlers, or adding catch-all events does not reduce the dependencies consumers must understand.

### Component data flow

- Must-read reference from `1.1`: [component-data-flow](references/component-data-flow.md)
- Use props down, events up as the primary model.
- Use `v-model` only for true two-way component contracts.
- Use typed, scoped provide/inject for shared descendant dependencies when intermediate components only relay them; reassess component boundaries first. See the data-flow reference for scope and ownership.
- Keep contracts explicit and typed with `defineProps`, `defineEmits`, and `InjectionKey` as needed.

### Composables

- Must-read reference from `1.1`: [composables](references/composables.md)
- Compose substantial stateful behavior from focused capabilities, including single-use workflows that improve code organization. Keep simple component-local logic local; use plain functions for pure calculations.
- Distinguish implementation ownership from the public facade. A coordinator connects capabilities and implements cross-capability operations; it should not contain all their implementations or re-export all their internals.
- Return consumer-facing state and actions. If a consumer needs unrelated groups of internals, review that consumer's responsibilities too. Encapsulate reactive bookkeeping so consumers can read current values without manually triggering invalidation.
- Keep DOM interaction and cleanup with its owning UI or composable. Preserve the explicit coordination other features need, such as committing a pending draft before saving.

## 3) Consider optional features only when requirements call for them

### 3.1 Standard optional features

Do not add these by default. Load the matching reference only when the requirement exists.

- Slots: parent needs to control child content/layout -> [component-slots](references/component-slots.md)
- Fallthrough attributes: wrapper/base components must forward attrs/events safely -> [component-fallthrough-attrs](references/component-fallthrough-attrs.md)
- Built-in component `<KeepAlive>` for stateful view caching -> [component-keep-alive](references/component-keep-alive.md)
- Built-in component `<Teleport>` for overlays/portals -> [component-teleport](references/component-teleport.md)
- Built-in component `<Suspense>` for async subtree fallback boundaries -> [component-suspense](references/component-suspense.md)
- Animation-related features: pick the simplest approach that matches the required motion behavior.
  - Built-in component `<Transition>` for enter/leave effects -> [transition](references/component-transition.md)
  - Built-in component `<TransitionGroup>` for animated list mutations -> [transition-group](references/component-transition-group.md)
  - Class-based animation for non-enter/leave effects -> [animation-class-based-technique](references/animation-class-based-technique.md)
  - State-driven animation for user-input-driven animation -> [animation-state-driven-technique](references/animation-state-driven-technique.md)

### 3.2 Less-common optional features

Use these only when there is explicit product or technical need.

- Directives: behavior is DOM-specific and not a good composable/component fit -> [directives](references/directives.md)
- Async components: heavy/rarely-used UI should be lazy loaded -> [component-async](references/component-async.md)
- Render functions only when templates cannot express the requirement -> [render-functions](references/render-functions.md)
- Plugins when behavior must be installed app-wide -> [plugins](references/plugins.md)
- State management patterns: app-wide shared state crosses feature boundaries -> [state-management](references/state-management.md)

## 4) Run performance optimization after behavior is correct

Performance work is a post-functionality pass. Do not optimize before core behavior is implemented and verified.

- Large list rendering bottlenecks -> [perf-virtualize-large-lists](references/perf-virtualize-large-lists.md)
- Static subtrees re-rendering unnecessarily -> [perf-v-once-v-memo-directives](references/perf-v-once-v-memo-directives.md)
- Over-abstraction in hot list paths -> [perf-avoid-component-abstraction-in-lists](references/perf-avoid-component-abstraction-in-lists.md)
- Expensive updates triggered too often -> [updated-hook-performance](references/updated-hook-performance.md)

## 5) Final self-check before finishing

- Core behavior works and matches requirements.
- Verify the affected behavior against the relevant guides. For bug fixes, repeat the original failing scenario. For navigation or store changes, check the resulting route and rendered state.
- Reactivity model is minimal and predictable.
- SFC structure and template rules are followed.
- Both sides of the boundary review pass: substantial separable responsibilities are not still concentrated in one implementation, and extracted units hide useful complexity rather than merely forward it.
- Public contracts are typed and hide internals. Trace a representative local change through the code: it should stay with its responsible UI/workflow and legitimate coordination, without unrelated forwarding edits.
- State has explicit ownership and lifetime; shared consumers use the same intended instance, independent instances remain independent, and side effects clean up with their owner.
- Refactors preserve existing behavior, including pending work and cross-feature operations. Use the project's applicable tests; API or file-size reductions alone are not evidence of success.
- Optional features are used only when requirements demand them.
- Performance changes were applied only after functionality was complete.

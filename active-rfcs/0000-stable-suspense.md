- Start Date: 2026-12-03
- Target Major Version: 3.x
- Reference Issues: [vuejs/rfcs#746](https://github.com/vuejs/rfcs/discussions/746), [vuejs/core#1347](https://github.com/vuejs/core/issues/1347), [vuejs/core#2142](https://github.com/vuejs/core/issues/2142), [vuejs/core#3795](https://github.com/vuejs/core/issues/3795), [vuejs/core#3986](https://github.com/vuejs/core/issues/3986), [vuejs/core#5247](https://github.com/vuejs/core/issues/5247), [vuejs/core#5376](https://github.com/vuejs/core/issues/5376), [vuejs/core#6482](https://github.com/vuejs/core/issues/6482), [vuejs/core#6811](https://github.com/vuejs/core/issues/6811), [vuejs/core#8495](https://github.com/vuejs/core/issues/8495), [vuejs/core#11344](https://github.com/vuejs/core/issues/11344), [vuejs/core#12460](https://github.com/vuejs/core/issues/12460)
- Implementation PR: TODO

# Summary

Make `<Suspense>` a stable feature:

1. **Specify the behavior.** What the root is, what counts as an async dependency, what happens to the content already on screen while new content loads, how events pair up, which lifecycle hooks run while content is pending, and what happens during SSR. Most of this is how `<Suspense>` already behaves, but much of it is not documented.
2. **Adjust loading, timeout and event behavior.** An async component that shows up inside displayed content after the boundary has resolved renders its own `loadingComponent` instead of being controlled by the boundary. A component with an `async setup()` and no `<Suspense>` ancestor renders once its setup succeeds. `timeout` no longer clears the current content when there is no fallback slot. Every initial render, including hydration, emits `pending`.
3. **Add error handling:** an `#error` slot and an `@error` event.
4. **Expose the pending state.** A template ref on `<Suspense>` gives an object with a reactive `pending`, instead of the root node of its content.

# Basic example

```vue
<script setup>
import { shallowRef, useTemplateRef } from 'vue'
import Home from './Home.vue' // both pages use top-level await
import Settings from './Settings.vue'

const page = shallowRef(Home)
const suspense = useTemplateRef('suspense')
</script>

<template>
  <button @click="page = Settings">Settings</button>
  <ProgressBar v-if="suspense?.pending" />

  <Suspense ref="suspense" :timeout="300">
    <component :is="page" />

    <template #fallback>
      <p>Loading…</p>
    </template>

    <template #error="{ error, retry }">
      <div>
        <p>Failed to load: {{ error.message }}</p>
        <button @click="retry">Retry</button>
      </div>
    </template>
  </Suspense>
</template>
```

- Initial render: `pending` is emitted and the fallback is shown. Once `Home` is ready it is displayed and `resolve` is emitted.
- Clicking "Settings": `pending` is emitted. `Home` stays on screen and remains interactive. If `Settings` is not ready within 300 ms, the fallback replaces `Home`. Once `Settings` is ready it is displayed and `resolve` is emitted.
- If the operation awaited in `Settings` rejects: the `#error` slot is displayed and `error` is emitted. "Retry" creates a new `Settings` instance and runs its setup again.
- `suspense.pending` is `true` from each `pending` until the matching `resolve` or `error`, so the progress bar shows while either page loads.

# Motivation

`<Suspense>` has been marked experimental since 3.0. Its design dates from 2020 ([vuejs/core#2099](https://github.com/vuejs/core/pull/2099)); the only addition since then is the `suspensible` prop. It is nevertheless widely used in production: Nuxt's root component, layouts and pages are all built on it. The feedback collected in [vuejs/rfcs#746](https://github.com/vuejs/rfcs/discussions/746) falls into three groups:

- **The behavioral contract is incomplete.** What state a component is in while its boundary is pending, when `onMounted` runs, how events pair up, and what happens during SSR can only be learned from the source or by experiment.
- **"Root" is not defined.** A boundary only waits again when its root is replaced, but what counts as the root has never been written down. When a wrapper component forwards a slot into `<Suspense>`, changes inside the forwarded slot do not make a resolved boundary pending again ([vuejs/core#5247](https://github.com/vuejs/core/issues/5247)); putting several sibling nodes in the default slot only produces a warning ([vuejs/core#3795](https://github.com/vuejs/core/issues/3795)).
- **Several behaviors produce unexpected results.** The `loadingComponent` of an async component that appears inside displayed content after the boundary has resolved is swallowed ([vuejs/core#6482](https://github.com/vuejs/core/issues/6482)). A component with `async setup()` and no `<Suspense>` ancestor never renders. With `timeout` set but no fallback slot, the content is cleared to nothing on timeout ([vuejs/core#3986](https://github.com/vuejs/core/issues/3986)). An initial render without async dependencies emits `resolve` but no `pending`, and so does hydration ([vuejs/core#5376](https://github.com/vuejs/core/issues/5376)). The boundary has no slot or event for a failed dependency ([vuejs/core#1347](https://github.com/vuejs/core/issues/1347)).

This RFC clarifies these behaviors; the observable changes are listed under "Adoption strategy". Two constraints:

- Keeping the current content on screen after a root replacement, and driving page transitions with `pending` / `resolve`, are relied upon by Nuxt and other frameworks. They must not change.
- The specification only uses template-level concepts (nodes, `key`, slots). It does not depend on how the renderer is implemented.

Out of scope:

- **`<Suspense>` is not a data-fetching layer.** It is a reveal boundary: once a subtree has started rendering, it waits for the async dependencies inside and then displays the result. Prefetching before render, and parent-child loading waterfalls, belong to the router or to the application's own data layer.
- **Route navigation.** The chunk of a lazy route component is resolved by the router during navigation; by the time it renders it is no longer an async dependency. A navigation's loading state belongs to the router.
- **Streaming SSR fallbacks.** The server always waits for the content.

# Detailed design

## Terminology

- **Boundary**: one `<Suspense>` instance.
- **Root**: the single node of the default slot.
- **Pending**: the boundary is waiting for a set of async dependencies. The content being waited for is the **new content**; after a root replacement, the content that stays on screen is the **previous content**.
- **Pending cycle**: from one `pending` event to the matching `resolve`, or to `error` when the boundary handles a failure through its `#error` slot.
- **Dependencies of the cycle**: the async dependencies created inside the default slot's content while the boundary is pending, whether in the new content or in the previous content. When the root is replaced again while pending, the dependencies collected so far are abandoned and collection starts over.

## The root

The root is the single node of the default slot. Plain comments are ignored; several sibling nodes produce a warning in development and render nothing. Wrap them in an element or a component if you need more than one. A comment node left by `v-if`, a fragment produced by `<template v-if>` or `v-for`, and a `<slot />` outlet each count as one node. The fallback and error slots likewise take a single node.

A resolved boundary becomes pending again **only when its root is replaced**, that is, when the root node's type or `key` changes. Changes inside the root never make the boundary pending again.

So `<Suspense>` has to sit where the switch happens:

```vue
<!-- works: the node being switched is the root -->
<Suspense>
  <component :is="current" />
</Suspense>

<!-- does not work: the root is the <slot /> outlet; switching the content
     inside it does not make a resolved boundary pending again -->
<Suspense>
  <slot />
</Suspense>
```

A wrapper component can be written in two ways. It can take the component to render as a prop:

```vue
<!-- AsyncView.vue -->
<script setup>
defineProps(['is'])
</script>

<template>
  <Suspense>
    <component :is="is" />
    <template v-if="$slots.fallback" #fallback><slot name="fallback" /></template>
  </Suspense>
</template>
```

Or it can keep the slot and let its user signal a switch through a `key`. Changing the `key` on the `<slot />` outlet replaces the root, so the boundary becomes pending again:

```vue
<!-- AsyncView.vue -->
<script setup>
defineProps(['contentKey'])
</script>

<template>
  <Suspense>
    <slot :key="contentKey" />
    <template v-if="$slots.fallback" #fallback><slot name="fallback" /></template>
  </Suspense>
</template>

<!-- usage -->
<AsyncView :content-key="pageId">
  <component :is="pages[pageId]" />
</AsyncView>
```

## Async dependencies

A boundary waits for the dependencies of its current cycle. There are three kinds:

1. **Components with an `async setup()`**, including top-level `await` in `<script setup>`.
2. **Components defined with `defineAsyncComponent`.**
3. **Nested `<Suspense>` with `suspensible`**, see "Nested boundaries".

Async dependencies created inside the previous content while the boundary is pending are dependencies of the cycle too. Those created inside the displayed content after the boundary has resolved (a section of a page expanded on demand, for example) are not: a component with `async setup()` in that position renders once its setup succeeds, and an async component manages its own loading state, see below.

### When `<Suspense>` controls an async component's loading state

Async components are suspensible by default: when one is a dependency of a cycle, the boundary takes over, and the component's own `loadingComponent`, `delay` and `timeout` are ignored; its `errorComponent` still applies. Otherwise it manages its own loading state and shows its own `loadingComponent`, exactly as if `suspensible: false` were set.

`suspensible: false` remains an explicit opt-out: the component's loading state is never controlled by a boundary.

## Initial render

1. `pending` is emitted.
2. The default content is rendered. If it has async dependencies, it is built off-document, the fallback is displayed and `fallback` is emitted. `timeout` is ignored on the initial render: there is no previous content to keep, so the fallback is displayed immediately.
3. Once every dependency has settled, the content is displayed and `resolve` is emitted (unless a dependency fails and the boundary enters its error state, see "Error handling"). Without async dependencies, `pending` and `resolve` are emitted back to back in the same render.

Without a fallback slot, the boundary displays nothing while pending and does not emit `fallback`. Whether a fallback slot exists depends only on whether the template provides one; an empty `<template #fallback>` counts. To avoid a fallback that flashes, let the fallback content delay its own appearance, for example with a CSS animation that keeps it invisible for 200 ms.

## After a root replacement

1. `pending` is emitted.
2. The new content is rendered. Without async dependencies it replaces the previous content right away and `resolve` is emitted. Otherwise it is built off-document while the previous content stays on screen.
3. `timeout` (in milliseconds) decides how long the previous content stays:
   - unset: until the new content is ready.
   - `0`: the previous content is unmounted right away, the fallback is displayed and `fallback` is emitted.
   - greater than 0: once it elapses, the previous content is unmounted, the fallback is displayed and `fallback` is emitted. The timer starts with the pending cycle and is not restarted when the root is replaced again while pending.
   - without a fallback slot, `timeout` has no effect and the previous content stays.
4. Once every dependency of the cycle has settled, the new content replaces the previous content or the fallback, and `resolve` is emitted (unless the boundary enters its error state).

Once the previous content is unmounted, its state is gone: a later switch back to its root creates it afresh.

### The previous content stays live

While it stays on screen, the previous content remains interactive, and changes to the state it depends on, including the change that triggered the switch, keep triggering re-renders as usual. A previous page reading the route through Vue Router's `useRoute()`, for example, sees the new route. Switching to the new content means unmounting the previous content, so updates to it during this time rarely matter: its post-render work (`onUpdated`, `flush: 'post'` watchers, `onMounted` of newly mounted components, template ref assignment and the like) only runs after the previous content has been unmounted, and is dropped if the switch is abandoned. Dropped work is not made up for later: a `flush: 'post'` watcher that was triggered during the wait no longer reacts to later changes once the switch is abandoned, and `onUpdated` is not guaranteed to resume either. Logic the previous content still relies on after an abandoned switch belongs in a watcher with the default `flush: 'pre'` or with `flush: 'sync'`, which keep running during the wait. Function template refs are the exception: they are called during the re-render as usual (see "Lifecycle contract"). Content inside a nested `<Suspense>` of the previous content that has already resolved is not affected: its post-render work runs as usual.

### The root is replaced again while pending

- Back to the root of the previous content, which is still on screen: the new content is discarded, the previous content stays, and `resolve` is emitted.
- To a different root: the new content under construction and the dependencies collected so far are discarded, and the boundary waits for the newer content instead; `pending` is not emitted again. Switching back to the previous root after the previous content has been replaced by the fallback is handled the same way.

Discarded content follows the "When the content is discarded" column of the lifecycle contract.

### Nested `<Suspense>` inside the previous content

While an outer boundary is pending, a nested `<Suspense>` inside the previous content keeps updating as usual, but if its own root is replaced, that replacement is skipped and is not replayed later; it is performed when the component rendering the nested boundary next re-renders, which may be the update that switches the outer boundary back to the previous content.

The typical case is nested routes: while the outer boundary waits for the new page, the child route outlet inside the previous page does not start loading the new page's child route.

## Events

| Event      | Emitted                                                                                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pending`  | before the boundary starts rendering new content: initial render, hydration, root replacement of a resolved boundary; a replacement while already pending does not emit it again              |
| `fallback` | when the boundary starts switching to the fallback                                                                                                                                            |
| `resolve`  | when the pending cycle ends: the new content is ready, a synchronous render completed, the boundary switched back to the previous content, or the dependencies found during hydration settled |
| `error`    | when a dependency fails, see "Error handling"                                                                                                                                                 |

Rules:

- Every `pending` ends with `resolve`, or with `error` when the boundary handles a failure through its `#error` slot. The one exception is a boundary unmounted while pending: no closing event is emitted. Code that tracks pending boundaries through events has to remove an unmounted boundary from its count itself; a template ref (see "Reading the pending state") does not need that.
- `fallback` is emitted when the boundary starts switching to a provided fallback slot, including an empty one; CSS visibility plays no part. It is not emitted without a fallback slot, nor for a nested boundary inside the new content of a pending parent. Under `<Transition mode="out-in">` the fallback is inserted after the previous content has left, and not at all if the new content becomes ready first.
- `resolve` means the wait is over, not that the content is on screen: under `<Transition mode="out-in">` the new content is inserted after the previous content has left, and a nested boundary registered as a dependency of its parent gets its content into the document only when the parent reveals.
- With nesting, when the outer and the inner boundary start pending in the same render, the outer `pending` is emitted first. The order in which they emit `resolve` is not guaranteed: the inner boundary emits `resolve` when its own wait is over, and when it is the outer boundary's last dependency, the outer `resolve` is emitted first.
- `error` carries the error. With an `#error` slot it is emitted once per pending cycle, on the first failure, when the boundary enters its error state; like `resolve`, it does not mean the error content is on screen, since a nested boundary's error content reaches the document only when its parent reveals. Without an `#error` slot, `error` is emitted once per failed dependency.
- All events are client-only.

For example, when the outer boundary has a fallback slot and its only dependency is a `suspensible` inner boundary with async content, the initial render emits `outer:pending`, `inner:pending`, `outer:fallback`, `outer:resolve`, `inner:resolve`.

## Reading the pending state

A template ref on `<Suspense>` resolves to an object with one read-only, reactive property:

- `pending`: `true` from `pending` until the cycle ends with `resolve`, or with `error` when the boundary handles the failure through its `#error` slot. An `error` emitted without an `#error` slot does not end it.

The object stays the same for the whole life of the boundary. Like any template ref, it is `null` until the boundary has mounted and once it is unmounted, so combining several boundaries needs no cleanup, even for one unmounted while pending:

```vue
<script setup>
import { computed, useTemplateRef } from 'vue'

const main = useTemplateRef('main')
const aside = useTemplateRef('aside')
const loading = computed(() => !!(main.value?.pending || aside.value?.pending))
</script>
```

It serves the component that renders the boundary; a descendant reading its nearest boundary is not covered (see "Alternatives"). Like the events, it is client-only. Today the ref resolves to the root node of the content; to reach that node, or the content's component instance, put the ref on the content.

## Error handling

The `#error` slot and the `@error` event only cover failures of **the dependencies of the current cycle**. A failure inside already-displayed content after the boundary has resolved does not involve the boundary; the error propagates as usual.

**With an `#error` slot**: as soon as a dependency fails and nothing closer handles the failure (see "Error UI precedence" below), the boundary enters its error state. The new content under construction is unmounted (after a root replacement, the previous content is replaced as well), the `#error` slot is displayed and `error` is emitted; `resolve` is not emitted for this cycle. Every failure of the cycle counts as handled and does not propagate; later failures do not emit `error` again.

The slot receives `{ error, retry }`. While the boundary is in the error state, calling `retry()` or replacing the root starts a new pending cycle and recreates the default slot content; the initial-render rules apply, including when a fallback is displayed. `async setup()` functions run again; async components that already loaded successfully use their cached result, and those that failed call their loader again. A late failure from an abandoned cycle, or from a dependency abandoned when the root was replaced again, does not affect the current one.

```vue
<Suspense>
  <UserProfile :id="id" />
  <template #fallback>Loading…</template>
  <template #error="{ error, retry }">
    <div>
      <p>{{ error.message }}</p>
      <button @click="retry">Retry</button>
    </div>
  </template>
</Suspense>
```

**With only an `@error` listener**: the event is a notification. It neither changes what is rendered nor intercepts the error. `error` is emitted once per failed dependency; the cycle still ends with `resolve`, the failed component renders nothing (or its `errorComponent`, see below), and the error propagates as usual (`errorCaptured`, `app.config.errorHandler`). To intercept it, provide an `#error` slot, which may be empty.

**Failed components**: a component whose `async setup()` fails does not render its template. An empty comment node `<!---->` is rendered in its place, in development and production, on the client and on the server.

**Error UI precedence**: the first applicable option below determines what is displayed after a dependency fails; whether the error propagates is stated for each option.

1. The component's own `errorComponent`. It only covers loader failures, not failures of an `async setup()` inside a component that loaded successfully, and it only decides what to display: the error is still reported according to the existing `defineAsyncComponent` rules.
2. The nearest `<Suspense>` with an `#error` slot that counts the component as a dependency, directly or through `suspensible` inner boundaries; with nesting, the inner boundary before the outer one. The error does not propagate further.
3. Otherwise the error propagates as usual.

When a component handles its own failure through `errorComponent`, or an inner `<Suspense>` handles it through its own `#error` slot, the dependency counts as settled for the outer boundary, which resolves as usual. A failure inside a `suspensible` inner boundary without an `#error` slot reaches the outer boundary.

## Nested boundaries and `suspensible`

A `<Suspense>` only manages its own pending cycle and only displays its own fallback. Once an outer boundary has resolved, loading inside a nested boundary does not involve the outer one: it does not go back to its fallback and emits no events. Loading inside a nested boundary is observed through that boundary's own events.

The meaning of `suspensible`:

> When set, an inner `<Suspense>` created while the parent `<Suspense>` is pending becomes one of the parent's dependencies for that cycle: the parent waits for it to settle (resolve, or handle a failure through its own `#error` slot). In all other cases, the inner `<Suspense>` handles its own pending state just like one without `suspensible`. In both cases, the inner `<Suspense>` still emits its own events.

An inner boundary inside the parent's new content, which is not displayed yet, does not render its fallback content and does not emit `fallback`. One created inside the previous content displays its own fallback as usual when it is written directly in the template of a component that was already there; inside a component created during the wait, it is treated like one in the new content and its fallback is not displayed. If an inner boundary is unmounted before it settles, the parent stops waiting for it.

To aggregate several local loads into one global indicator, use a wrapper component at each switch point and aggregate through provide / inject:

```vue
<!-- AsyncSection.vue -->
<script setup>
import { inject, onScopeDispose } from 'vue'

defineProps(['is'])
const loading = inject('loading')
let pending = false

function start() {
  if (!pending) {
    pending = true
    loading.value++
  }
}

function end() {
  if (pending) {
    pending = false
    loading.value--
  }
}

// no closing event when unmounted while pending, or discarded together
// with content that was never revealed: close the count ourselves
onScopeDispose(end)
</script>

<template>
  <Suspense suspensible @pending="start" @resolve="end">
    <component :is="is" />
  </Suspense>
</template>
```

## Lifecycle contract

During client-side rendering, a pending boundary prepares its new content in memory before displaying it. The table lists what runs right away, what is deferred until the content is revealed, and what runs when the content is discarded first. SSR and hydration are covered below.

| Stage                | Runs as usual                                                                                                                | Deferred until reveal                                                                                                    | When the content is discarded                                                   |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| `setup` not finished | `setup`; `flush: 'pre'` and `flush: 'sync'` watchers registered before the first `await`                                     | `flush: 'post'` watchers registered before the first `await`                                                             | `onBeforeUnmount`, `onScopeDispose`                                             |
| Built, not revealed  | `setup`, `onBeforeMount`, render; re-renders and `flush: 'pre'` watchers triggered by state changes                          | `onMounted`, `onUpdated`, `flush: 'post'` watchers, template ref assignment (except function refs), `<Transition>` enter | `onBeforeUnmount`, `onScopeDispose`; deferred work and `onUnmounted` do not run |
| Revealed             | same as without `<Suspense>` (for the exception once it becomes the previous content, see "The previous content stays live") |                                                                                                                          |                                                                                 |

The first call of a watcher created with `immediate: true` runs at registration, whatever its `flush`.

A function template ref (`:ref="el => { … }"`) is not deferred: it is called as soon as its node is rendered. In new content being prepared, the element exists at that point but is not in the document yet; if the content is discarded, the function is called once more with `null`. It is also called as usual when the previous content re-renders during the wait. Work that needs the element to be in the document (measuring, `focus()`) belongs in `onMounted`.

Content is discarded when the root is replaced again while pending, when the boundary enters its error state, and when the boundary itself is unmounted. A single component can also be removed from the new content before it is revealed, by a `v-if` for example. In all these cases the component never ran `onMounted`, so it does not run `onUnmounted` either: `onUnmounted()` is not a place for cleanup that must always happen, `onScopeDispose()` is. Consequently:

- `onMounted()` is the signal that the component's DOM has been inserted; `nextTick()` is not.
- Release resources acquired in `setup()` (subscriptions, timers, listeners) with `onScopeDispose()`, not with `onUnmounted()`: `onScopeDispose()` runs whenever the component goes away, displayed or not. Clean up resources acquired in `onMounted()` with `onUnmounted()`.
- On the server there are no re-renders and no `flush: 'pre'` / `flush: 'post'` watcher runs; only `flush: 'sync'` watchers react to changes. An `async setup()` that waits for a re-render, or for a `flush: 'pre'` / `flush: 'post'` watcher to run, never finishes on the server.

Order on a root replacement, when the previous content is kept until the new content is ready and no transition is involved: `setup` and `onBeforeMount` of the new content run while it is being built. When the new content is ready, the previous content's `onBeforeUnmount` hooks run, the boundary emits `resolve`, the new content's `onMounted` hooks run, and finally the previous content's `onUnmounted` hooks. Once the boundary has resolved, switches below the root behave as they do without `<Suspense>`. Template refs point at the new content once the switch is complete.

## `async setup()` without a boundary

A component with `async setup()` also renders without a `<Suspense>` ancestor. An empty comment node holds its place while setup is pending. If setup succeeds before the component is unmounted, the component renders in place; if it fails, the error goes through the usual error handling.

For a server-rendered component, the client hydrates the existing DOM once setup succeeds; until then the server-rendered DOM stays visible.

## Combined with other built-ins

- **`<Transition>`**: with `<Transition mode="out-in"><Suspense>`, the new content enters after the previous content has left, and the fallback is likewise displayed after the leave.
- **`<KeepAlive>`**: with `<KeepAlive><Suspense :key>`, `<KeepAlive>` caches the content component inside the boundary. On re-entry the content is not loaded again and the boundary resolves synchronously; `pending` and `resolve` are emitted as usual. With `<Suspense><KeepAlive><component :is>`, the root is the `<KeepAlive>`, so switching its child is not a root replacement, and an async child that appears after the boundary has resolved shows its own `loadingComponent`.

These combinations remain supported; the loading and event rules of this RFC apply inside them as well.

## SSR and hydration

On the server:

- The server waits for every `async setup()` and server-prefetch hook (`onServerPrefetch()` / `serverPrefetch`) inside the default content, then renders it. The fallback is never rendered.
- No `<Suspense>` events are emitted. When `await renderToString(app)` returns, server-side rendering is complete.
- The `#error` slot is not rendered. When an `async setup()` fails, the error goes through the application's error handling and the component renders `<!---->` in the HTML. In development, an error that no handler captures rejects `renderToString()` instead.

On the client, during hydration:

- `pending` is emitted, the server-rendered DOM is adopted, and `resolve` is emitted once the dependencies settle. The fallback is not displayed. A component with a lazy hydration strategy may still be unhydrated at that point.
- If the root is replaced before hydration completes, the server DOM is kept as the previous content until the new content is ready.
- A component that failed on the server runs its setup again on the client. If it succeeds, the client result wins (development warns about the hydration mismatch); if it fails again, "Error handling" applies.

## With Vue Router

Loading a route can involve two stages. Vue Router loads lazy route components during navigation; that loading is not tracked by `<Suspense>`. When the route component renders, `<Suspense>` waits for the `async setup()` functions in that component and its descendants. Recommended structure:

```vue
<RouterView v-slot="{ Component }">
  <Suspense>
    <component :is="Component" />
    <template #fallback>Loading…</template>
  </Suspense>
</RouterView>
```

A global loading indicator covering the whole navigation belongs to the router's navigation guards or Data Loaders.

# Alternatives

- **Let the outer boundary observe loading in nested boundaries**, for example by forwarding the inner `pending` / `resolve` to the outer one. Not adopted: local loading is best shown locally; a global progress bar usually follows navigation; and when aggregation is wanted, which loads count (the initial render, failures, boundaries deactivated by `<KeepAlive>`) differs from one application to the next, with no natural default. A wrapper component covers it, see "Nested boundaries".
- **Look through slot outlets when determining the root**, so that `<Suspense><slot /></Suspense>` can become pending again ([vuejs/core#5247](https://github.com/vuejs/core/issues/5247)). Not adopted: the renderer would have to look through the outlet to find the root, and a wrapper component gets the same result with a prop or `<slot :key>`.
- **Render several sibling nodes as one group root** ([vuejs/core#3795](https://github.com/vuejs/core/issues/3795)). Not adopted: the nodes share no `key`, so the group could never be replaced and only the initial render would wait, which differs from the rule for a single root and invites confusion. Wrap the nodes instead.
- **Let loading below the root start a new pending cycle**, so that the outer boundary shows its fallback again. Not adopted: the 3.0 design removed this on purpose; local loading inside a page would replace the page already displayed with the fallback. A local `<Suspense>` covers it.
- **Hide the previous content instead of unmounting it** while the fallback is displayed. Not adopted: it needs a new prop and a hidden state.
- **Special handling for updates inside the previous content while the boundary waits**: running its post-render work as usual, leaving its new async dependencies out of the cycle, holding a nested boundary's root replacement and performing it on switch-back. Not adopted: switching to the new content means discarding the previous content, so those updates rarely matter; the wait is usually short, and an update of the previous content during it is an edge case in itself.
- **Freeze the previous content while pending.** Not adopted: Vue has no state forking, and the previous content must stay interactive. To shield it from new state, pass immutable values or snapshots as props.
- **Imperative APIs for reading the nearest boundary's state from a descendant (`useSuspense()`) or registering an async dependency (`waitFor()`).** Not adopted: the component that renders a boundary reads its state through a template ref, and a descendant reading its nearest boundary needs a design of its own. A child component with `async setup()` can represent the asynchronous work while taking part in the existing error-handling and SSR behavior.
- **Expose the pending state through `v-model:pending` or a slot prop.** Not adopted: `v-model` implies that the parent can write the state, and a slot prop is only visible inside the boundary, while the state is usually needed next to it.
- **Loading and error options on components with `async setup()`**, like those of `defineAsyncComponent`. Not adopted: a local `<Suspense>` with `#fallback` and `#error` slots provides the same states.
- **Default `timeout` of 0.** Not adopted: with a fallback slot, it would replace the previous content right after a root replacement, breaking the page transitions that rely on keeping it.
- **A separate `#timeout` slot for a "taking longer than expected" message.** Not adopted: a component in the fallback slot can show that message after a delay.

# Adoption strategy

This RFC ships in a minor release, which also removes the experimental flag. `#error`, `@error` and `retry` are purely additive. Everything else in this RFC describes current behavior, except the changes below:

| Scenario                                                                                                                             | Today                                                                                                                                                                                                 | This RFC                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Events of a synchronous first render**: the default slot has no async dependency, or `<KeepAlive>` re-enters a cached `<Suspense>` | `resolve` is emitted without a preceding `pending`                                                                                                                                                    | `pending` is emitted first, then `resolve`, in the same render                                                            |
| **Events during hydration**                                                                                                          | `resolve` is emitted once the dependencies found during hydration settle, without a preceding `pending`                                                                                               | `pending` is emitted when hydration begins, `resolve` once the dependencies settle                                        |
| **Event order of a first render with async dependencies**                                                                            | `pending` is emitted after the default slot has been rendered; with nested boundaries the inner `pending` therefore comes before the outer one                                                        | `pending` is emitted before the default slot is rendered; the outer `pending` comes first                                 |
| **`fallback` event without a `#fallback` slot**, on a first render with async dependencies                                           | `fallback` is emitted although there is nothing to show                                                                                                                                               | `fallback` is not emitted                                                                                                 |
| **`fallback` event of a `suspensible` inner boundary** inside the new content of its pending parent                                  | the inner `fallback` is emitted and the fallback content is rendered in memory                                                                                                                        | neither happens                                                                                                           |
| **Async component created inside displayed content after the boundary has resolved**, for example a section expanded on demand       | the boundary takes it over: an empty comment is rendered while it loads, and its `loadingComponent`, `delay` and `timeout` are ignored ([vuejs/core#6482](https://github.com/vuejs/core/issues/6482)) | it loads on its own and shows its `loadingComponent`, exactly as without `<Suspense>`                                     |
| **`timeout` without a `#fallback` slot** elapses after a root replacement                                                            | the previous content is removed and nothing is displayed until the new content is ready; `fallback` is emitted ([vuejs/core#3986](https://github.com/vuejs/core/issues/3986))                         | the previous content stays until the new content is ready; `timeout` has no effect and `fallback` is not emitted          |
| **`async setup()` without a `<Suspense>` ancestor**                                                                                  | the component never renders: an empty comment stays in its place, and development warns                                                                                                               | the component renders once its setup succeeds, with an empty comment holding its place until then; the warning is removed |
| **`onUnmounted` of a component that was never displayed**: removed by `v-if` while the boundary waits                                | `onUnmounted` runs when the new content is displayed, although `onMounted` never did                                                                                                                  | `onUnmounted` does not run; use `onScopeDispose()` for cleanup that must happen anyway                                    |
| **Template ref on `<Suspense>`**                                                                                                     | resolves to the root node of the displayed content; it is only updated when the component rendering the boundary re-renders, so once the boundary resolves on its own it can point at a removed node  | resolves to an object with a reactive `pending`, the same for the whole life of the boundary                              |

What to check in existing code:

- `@pending` now also fires on synchronous first renders, on `<KeepAlive>` re-entry and when hydration begins. On a synchronous render, a loading flag toggled by `@pending` / `@resolve` is set and cleared in the same render; during hydration it stays set until the dependencies settle. Code that counts pending boundaries keeps working.
- To wait for an async component that appears inside displayed content after the boundary has resolved, wrap it in its own `<Suspense>`.
- To clear the previous content on `timeout` without showing anything, add an empty `<template #fallback />`.
- `onUnmounted()` only runs for components that were displayed. Move the cleanup of resources acquired in `setup()` from `onUnmounted()` to `onScopeDispose()`, which also runs for a component removed before it was displayed.
- A template ref on `<Suspense>` no longer gives a DOM node; put the ref on the content instead. A search of public code on GitHub found no ref on `<Suspense>`.

- Start Date: 2026-12-03
- Target Major Version: 3.x
- Reference Issues: [vuejs/rfcs#746](https://github.com/vuejs/rfcs/discussions/746), [vuejs/core#1347](https://github.com/vuejs/core/issues/1347), [vuejs/core#2142](https://github.com/vuejs/core/issues/2142), [vuejs/core#3795](https://github.com/vuejs/core/issues/3795), [vuejs/core#3986](https://github.com/vuejs/core/issues/3986), [vuejs/core#5247](https://github.com/vuejs/core/issues/5247), [vuejs/core#5376](https://github.com/vuejs/core/issues/5376), [vuejs/core#6482](https://github.com/vuejs/core/issues/6482), [vuejs/core#6811](https://github.com/vuejs/core/issues/6811), [vuejs/core#8495](https://github.com/vuejs/core/issues/8495), [vuejs/core#11344](https://github.com/vuejs/core/issues/11344), [vuejs/core#12460](https://github.com/vuejs/core/issues/12460)
- Implementation PR: TODO

# Summary

Make `<Suspense>` a stable feature:

1. **Specify the behavior.** Define what the root is, what counts as an async dependency, what happens to the content already on screen while new content loads, how events pair up, which lifecycle hooks run while content is pending, and what happens during SSR. Most of this is current behavior, but much of it is not documented.
2. **Adjust loading, timeout and event behavior.** An async component that shows up inside displayed content after the boundary has resolved renders its own `loadingComponent`, and the boundary no longer controls it. A component with an `async setup()` and no `<Suspense>` ancestor renders once its setup succeeds. Without a `#fallback` slot, `timeout` no longer clears the current content. Every initial render, including hydration, emits `pending`.
3. **Add error handling.** The boundary gets an `#error` slot and an `@error` event.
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

- On the initial render, the boundary emits `pending` and displays the fallback. Once `Home` is ready, the boundary displays it and emits `resolve`.
- When the user clicks "Settings", the boundary emits `pending`. `Home` stays on screen and remains interactive. If `Settings` is not ready within 300 ms, the fallback replaces `Home`. Once `Settings` is ready, the boundary displays it and emits `resolve`.
- If the operation that `Settings` awaits rejects, the boundary displays the `#error` slot and emits `error`. "Retry" creates a new `Settings` instance and runs its setup again.
- `suspense.pending` is `true` from each `pending` until the matching `resolve` or `error`, so the progress bar shows while either page loads.

# Motivation

`<Suspense>` has been marked experimental since 3.0. Its design dates from 2020 ([vuejs/core#2099](https://github.com/vuejs/core/pull/2099)), and the only addition since then is the `suspensible` prop. Even so, many applications use it in production, and Nuxt builds its root component, layouts and pages on it. The feedback collected in [vuejs/rfcs#746](https://github.com/vuejs/rfcs/discussions/746) falls into three groups:

- **The behavioral contract is incomplete.** Only the source code or experiments tell what state a component is in while its boundary is pending, when `onMounted` runs, how events pair up, and what happens during SSR.
- **"Root" is not defined.** A boundary only waits again when its root is replaced, but what counts as the root has never been written down. When a wrapper component forwards a slot into `<Suspense>`, changes inside the forwarded slot do not make a resolved boundary pending again ([vuejs/core#5247](https://github.com/vuejs/core/issues/5247)). Several sibling nodes in the default slot only produce a warning ([vuejs/core#3795](https://github.com/vuejs/core/issues/3795)).
- **Several behaviors produce unexpected results.** An async component that appears inside displayed content after the boundary has resolved never shows its `loadingComponent` ([vuejs/core#6482](https://github.com/vuejs/core/issues/6482)). A component with `async setup()` and no `<Suspense>` ancestor never renders. With `timeout` set but no `#fallback` slot, the boundary clears the content on timeout and displays nothing ([vuejs/core#3986](https://github.com/vuejs/core/issues/3986)). An initial render without async dependencies emits `resolve` but no `pending`, and so does hydration ([vuejs/core#5376](https://github.com/vuejs/core/issues/5376)). The boundary has no slot or event for a failed dependency ([vuejs/core#1347](https://github.com/vuejs/core/issues/1347)).

This RFC specifies these behaviors. "Adoption strategy" lists the observable changes. Two constraints apply:

- Nuxt and other frameworks rely on keeping the current content on screen after a root replacement and on driving page transitions with `pending` / `resolve`. These behaviors must not change.
- The specification only uses template-level concepts such as nodes, `key` and slots. It does not depend on how the renderer is implemented.

The following are out of scope:

- **`<Suspense>` is not a data-fetching layer.** It is a reveal boundary. Once a subtree has started rendering, the boundary waits for the async dependencies inside and then displays the result. Prefetching before render and parent-child loading waterfalls belong to the router or to the application's own data layer.
- **Route navigation.** The router resolves the chunk of a lazy route component during navigation, so by the time the component renders it is no longer an async dependency. A navigation's loading state belongs to the router.
- **Streaming SSR fallbacks.** The server always waits for the content.

# Detailed design

## Terminology

- **Boundary**: one `<Suspense>` instance.
- **Root**: the single node of the default slot.
- **Pending**: the boundary is waiting for a set of async dependencies. The content being waited for is the **new content**. After a root replacement, the content that stays on screen is the **previous content**.
- **Pending cycle**: the span from one `pending` event to the matching `resolve`, or to `error` when the boundary handles a failure through its `#error` slot.
- **Dependencies of the cycle**: the async dependencies created inside the default slot's content while the boundary is pending, in the new content or in the previous content. When the root is replaced again while pending, the boundary abandons the dependencies collected so far and starts collecting again.

## The root

The root is the single node of the default slot. Plain comments are ignored. Several sibling nodes produce a warning in development and render nothing, so wrap them in an element or a component if you need more than one. A comment node left by `v-if`, a fragment produced by `<template v-if>` or `v-for`, and a `<slot />` outlet each count as one node. The `#fallback` and `#error` slots also take a single node.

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

Async dependencies created inside the previous content while the boundary is pending are dependencies of the cycle too. Those created inside the displayed content after the boundary has resolved, such as a section of a page expanded on demand, are not. In that position, a component with `async setup()` renders once its setup succeeds, and an async component manages its own loading state, as described below.

### When `<Suspense>` controls an async component's loading state

Async components are suspensible by default. When one is a dependency of a cycle, the boundary takes over and ignores the component's own `loadingComponent`, `delay` and `timeout`. Its `errorComponent` still applies. Otherwise the component manages its own loading state and shows its own `loadingComponent`, as if `suspensible: false` were set.

`suspensible: false` remains an explicit opt-out. A boundary never controls the loading state of such a component.

## Initial render

1. The boundary emits `pending`.
2. The boundary renders the default content. If the content has async dependencies, the boundary builds it off-document, displays the fallback and emits `fallback`. The boundary ignores `timeout` on the initial render. There is no previous content to keep, so it displays the fallback immediately.
3. Once every dependency has settled, the boundary displays the content and emits `resolve`, unless a dependency fails and the boundary enters its error state (see "Error handling"). Without async dependencies, the boundary emits `pending` and `resolve` back to back in the same render.

Without a `#fallback` slot, the boundary displays nothing while pending and does not emit `fallback`. Whether a `#fallback` slot exists depends only on whether the template provides one, and an empty `<template #fallback>` counts. To keep a fallback from flashing, let the fallback content delay its own appearance, for example with a CSS animation that keeps it invisible for 200 ms.

## After a root replacement

1. The boundary emits `pending`.
2. The boundary renders the new content. Without async dependencies, the new content replaces the previous content right away and the boundary emits `resolve`. Otherwise the boundary builds it off-document while the previous content stays on screen.
3. `timeout`, in milliseconds, decides how long the previous content stays:
   - unset: until the new content is ready.
   - `0`: the boundary unmounts the previous content right away, displays the fallback and emits `fallback`.
   - greater than 0: once the timeout elapses, the boundary unmounts the previous content, displays the fallback and emits `fallback`. The timer starts with the pending cycle and does not restart when the root is replaced again while pending.
   - without a `#fallback` slot, `timeout` has no effect and the previous content stays.
4. Once every dependency of the cycle has settled, the new content replaces the previous content or the fallback, and the boundary emits `resolve`, unless it enters its error state.

Once the boundary has unmounted the previous content, that content's state is gone. A later switch back to its root creates it afresh.

### The previous content stays live

While the previous content stays on screen, it remains interactive. Changes to the state it depends on, including the change that triggered the switch, keep triggering re-renders as usual. For example, a previous page that reads the route through Vue Router's `useRoute()` sees the new route.

Switching to the new content means unmounting the previous content, so updates to it during the wait rarely matter. Its post-render work only runs after the previous content has been unmounted, and is dropped if the switch is abandoned. Post-render work means `onUpdated`, `onMounted` of newly mounted components, template ref assignment and the like. `flush: 'post'` watchers are deferred in the same way, but not dropped. If the switch is abandoned, the ones triggered during the wait run then.

Dropped work is not made up for later, and `onUpdated` is not guaranteed to resume once the switch is abandoned. Put logic that the previous content still relies on after an abandoned switch in a watcher. With the default `flush: 'pre'` or with `flush: 'sync'`, the watcher keeps running during the wait. With `flush: 'post'`, it runs once the switch is abandoned, and a template ref first assigned during the wait can still be `null` at that point.

Function template refs are the exception. They are called during the re-render as usual (see "Lifecycle contract"). Content inside an already resolved nested `<Suspense>` of the previous content is not affected either, and its post-render work runs as usual.

### The root is replaced again while pending

- If the root switches back to the root of the previous content, which is still on screen, the boundary discards the new content, keeps the previous content and emits `resolve`.
- If the root switches to a different root, the boundary discards the new content under construction and the dependencies collected so far, and waits for the newer content instead. It does not emit `pending` again. A switch back to the previous root after the fallback has replaced the previous content works the same way.

Discarded content follows the "When the content is discarded" column of the lifecycle contract.

### Nested `<Suspense>` inside the previous content

While an outer boundary is pending, a nested `<Suspense>` inside the previous content keeps updating as usual. If the nested boundary's own root is replaced, though, the replacement is skipped and not replayed later. It is performed the next time the component that renders the nested boundary re-renders. That re-render may be the update that switches the outer boundary back to the previous content.

The typical case is nested routes. While the outer boundary waits for the new page, the child route outlet inside the previous page does not start loading the new page's child route.

## Events

| Event      | Emitted                                                                                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pending`  | before the boundary starts rendering new content: initial render, hydration, root replacement of a resolved boundary; a replacement while already pending does not emit it again              |
| `fallback` | when the boundary starts switching to the fallback                                                                                                                                            |
| `resolve`  | when the pending cycle ends: the new content is ready, a synchronous render completed, the boundary switched back to the previous content, or the dependencies found during hydration settled |
| `error`    | when a dependency fails, see "Error handling"                                                                                                                                                 |

The events follow these rules:

- Every `pending` ends with `resolve`, or with `error` when the boundary handles a failure through its `#error` slot. The one exception is a boundary unmounted while pending, which emits no closing event. Code that tracks pending boundaries through events has to remove an unmounted boundary from its count itself. A template ref (see "Reading the pending state") does not need that.
- The boundary emits `fallback` when it starts switching to a provided `#fallback` slot, including an empty one. CSS visibility plays no part. A boundary without a `#fallback` slot does not emit `fallback`, and neither does a nested boundary inside the new content of a pending parent. Under `<Transition mode="out-in">`, the fallback is inserted after the previous content has left, and not at all if the new content becomes ready first.
- `resolve` means the wait is over, not that the content is on screen. Under `<Transition mode="out-in">`, the new content is inserted after the previous content has left. A nested boundary registered as a dependency of its parent gets its content into the document only when the parent reveals.
- With nesting, when the outer and the inner boundary start pending in the same render, the outer boundary emits `pending` first. The order of their `resolve` events is not guaranteed. The inner boundary emits `resolve` when its own wait is over, and when it is the outer boundary's last dependency, the outer `resolve` comes first.
- `error` carries the error. With an `#error` slot, the boundary emits `error` once per pending cycle, on the first failure, when it enters its error state. Like `resolve`, `error` does not mean the error content is on screen, since a nested boundary's error content reaches the document only when its parent reveals. Without an `#error` slot, the boundary emits `error` once per failed dependency.
- All events are client-only.

For example, take an outer boundary with a `#fallback` slot whose only dependency is a `suspensible` inner boundary with async content. The initial render emits `outer:pending`, `inner:pending`, `outer:fallback`, `outer:resolve`, `inner:resolve`.

## Reading the pending state

A template ref on `<Suspense>` resolves to an object with one read-only, reactive property:

- `pending`: `true` from `pending` until the cycle ends with `resolve`, or with `error` when the boundary handles the failure through its `#error` slot. An `error` emitted without an `#error` slot does not end it.

The object stays the same for the whole life of the boundary. Like any template ref, it is `null` until the boundary has mounted and once it is unmounted. Combining several boundaries therefore needs no cleanup, even for one unmounted while pending:

```vue
<script setup>
import { computed, useTemplateRef } from 'vue'

const main = useTemplateRef('main')
const aside = useTemplateRef('aside')
const loading = computed(() => !!(main.value?.pending || aside.value?.pending))
</script>
```

The ref serves the component that renders the boundary. A descendant that reads its nearest boundary is not covered (see "Alternatives"). Like the events, the ref is client-only. Today the ref resolves to the root node of the content. To reach that node, or the content's component instance, put the ref on the content.

## Error handling

The `#error` slot and the `@error` event only cover failures of **the dependencies of the current cycle**. A failure inside already displayed content after the boundary has resolved does not involve the boundary, and the error propagates as usual.

**With an `#error` slot.** As soon as a dependency fails and nothing closer handles the failure (see "Error UI precedence" below), the boundary enters its error state. It unmounts the new content under construction, displays the `#error` slot and emits `error`. After a root replacement, the error content also replaces the previous content. The boundary does not emit `resolve` for this cycle. Every failure of the cycle counts as handled and does not propagate, and later failures do not emit `error` again.

The slot receives `{ error, retry }`. While the boundary is in the error state, calling `retry()` or replacing the root starts a new pending cycle and recreates the default slot content. The initial-render rules apply, including when a fallback is displayed. `async setup()` functions run again. Async components that already loaded successfully use their cached result, and those that failed call their loader again. A late failure from an abandoned cycle, or from a dependency abandoned when the root was replaced again, does not affect the current cycle.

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

**With only an `@error` listener.** The event is a notification. It neither changes what is rendered nor intercepts the error. The boundary emits `error` once per failed dependency, and the cycle still ends with `resolve`. The failed component renders nothing, or its `errorComponent` (see below), and the error propagates as usual through `errorCaptured` and `app.config.errorHandler`. To intercept the error, provide an `#error` slot, which may be empty.

**Failed components.** A component whose `async setup()` fails does not render its template. An empty comment node `<!---->` is rendered in its place, in development and production, on the client and on the server.

**Error UI precedence.** The first applicable option below determines what is displayed after a dependency fails. Each option states whether the error propagates.

1. The component's own `errorComponent`. It only covers loader failures, not failures of an `async setup()` inside a component that loaded successfully. It only decides what to display, and the error is still reported according to the existing `defineAsyncComponent` rules.
2. The nearest `<Suspense>` with an `#error` slot that counts the component as a dependency, directly or through `suspensible` inner boundaries. With nesting, the inner boundary comes before the outer one. The error does not propagate further.
3. Otherwise the error propagates as usual.

When a component handles its own failure through `errorComponent`, or an inner `<Suspense>` handles it through its own `#error` slot, the dependency counts as settled for the outer boundary, which resolves as usual. A failure inside a `suspensible` inner boundary without an `#error` slot reaches the outer boundary.

## Nested boundaries and `suspensible`

A `<Suspense>` only manages its own pending cycle and only displays its own fallback. Once an outer boundary has resolved, loading inside a nested boundary does not involve the outer one. The outer boundary does not go back to its fallback and emits no events. To observe loading inside a nested boundary, listen to that boundary's own events.

`suspensible` is defined as follows:

> When set, an inner `<Suspense>` created while the parent `<Suspense>` is pending becomes one of the parent's dependencies for that cycle. The parent waits for it to settle, which means to resolve or to handle a failure through its own `#error` slot. In all other cases, the inner `<Suspense>` handles its own pending state like one without `suspensible`. In both cases, the inner `<Suspense>` still emits its own events.

An inner boundary inside the parent's new content, which is not displayed yet, does not render its fallback content and does not emit `fallback`. An inner boundary created inside the previous content displays its own fallback as usual when it is written directly in the template of a component that was already there. Inside a component created during the wait, it is treated like one in the new content and does not display its fallback. If an inner boundary is unmounted before it settles, the parent stops waiting for it.

To combine several local loads into one global indicator, use a wrapper component at each switch point and count the loads through provide / inject:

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

A function template ref (`:ref="el => { … }"`) is not deferred. It is called as soon as its node is rendered. In new content being prepared, the element exists at that point but is not in the document yet. If the content is discarded, the function is called once more with `null`. It is also called as usual when the previous content re-renders during the wait. Work that needs the element in the document, such as measuring or `focus()`, belongs in `onMounted`.

Content is discarded when the root is replaced again while pending, when the boundary enters its error state, and when the boundary itself is unmounted. A single component can also be removed from the new content before it is revealed, by a `v-if` for example. In all these cases the component never ran `onMounted`, so it does not run `onUnmounted` either. Cleanup that must always happen belongs in `onScopeDispose()`, not in `onUnmounted()`. In practice:

- `onMounted()` is the signal that the component's DOM has been inserted. `nextTick()` is not.
- Release resources acquired in `setup()`, such as subscriptions, timers and listeners, with `onScopeDispose()` instead of `onUnmounted()`. `onScopeDispose()` runs whenever the component goes away, displayed or not. Clean up resources acquired in `onMounted()` with `onUnmounted()`.
- On the server there are no re-renders and no `flush: 'pre'` / `flush: 'post'` watcher runs. Only `flush: 'sync'` watchers react to changes. An `async setup()` that waits for a re-render, or for a `flush: 'pre'` / `flush: 'post'` watcher to run, never finishes on the server.

On a root replacement where the previous content is kept until the new content is ready and no transition is involved, hooks run in this order:

1. `setup` and `onBeforeMount` of the new content run while it is being built.
2. When the new content is ready, the previous content's `onBeforeUnmount` hooks run.
3. The boundary emits `resolve`.
4. The new content's `onMounted` hooks run.
5. The previous content's `onUnmounted` hooks run.

Once the boundary has resolved, switches below the root behave as they do without `<Suspense>`. Template refs point at the new content once the switch is complete, with one exception on a root replacement. Function refs of the new content are called while it is being built, and those of the previous content are called with `null` later, when it is unmounted. A function that stores its argument for both, such as `:ref="el => (current = el)"` on the root, therefore ends up with `null`. Use `ref="name"` or `useTemplateRef()` there instead.

## `async setup()` without a boundary

A component with `async setup()` also renders without a `<Suspense>` ancestor. An empty comment node holds its place while setup is pending. If setup succeeds before the component is unmounted, the component renders in place. If setup fails, the error goes through the usual error handling.

For a server-rendered component, the client hydrates the existing DOM once setup succeeds. Until then the server-rendered DOM stays visible.

## Combined with other built-ins

- **`<Transition>`.** With `<Transition mode="out-in"><Suspense>`, the new content enters after the previous content has left, and the fallback is also displayed after the leave.
- **`<KeepAlive>`.** With `<KeepAlive><Suspense :key>`, `<KeepAlive>` caches the content component inside the boundary. On re-entry the content does not load again, the boundary resolves synchronously, and `pending` and `resolve` are emitted as usual. With `<Suspense><KeepAlive><component :is>`, the root is the `<KeepAlive>`, so switching its child is not a root replacement, and an async child that appears after the boundary has resolved shows its own `loadingComponent`. The `#fallback` and `#error` slots are not cached. Their components are created each time the boundary displays them and unmounted when it stops. Content whose setup failed is unmounted and is not cached either.

These combinations remain supported, and the loading and event rules of this RFC apply inside them as well.

## SSR and hydration

On the server:

- The server waits for every `async setup()` and server-prefetch hook (`onServerPrefetch()` / `serverPrefetch`) inside the default content, then renders it. The fallback is never rendered.
- No `<Suspense>` events are emitted. When `await renderToString(app)` returns, server-side rendering is complete.
- The `#error` slot is not rendered. When an `async setup()` fails, the error goes through the application's error handling and the component renders `<!---->` in the HTML. In development, an error that no handler captures rejects `renderToString()` instead.

On the client, during hydration:

- The boundary emits `pending`, adopts the server-rendered DOM, and emits `resolve` once the dependencies settle. The fallback is not displayed. A component with a lazy hydration strategy may still be unhydrated at that point.
- If the root is replaced before hydration completes, the boundary keeps the server-rendered DOM as the previous content until the new content is ready.
- A component that failed on the server runs its setup again on the client. If it succeeds, the client result is used and development warns about the hydration mismatch. If it fails again, "Error handling" applies.

## With Vue Router

Loading a route can involve two stages. Vue Router loads lazy route components during navigation, and `<Suspense>` does not track that loading. When the route component renders, `<Suspense>` waits for the `async setup()` functions in that component and its descendants. The recommended structure is:

```vue
<RouterView v-slot="{ Component }">
  <Suspense>
    <component :is="Component" />
    <template #fallback>Loading…</template>
  </Suspense>
</RouterView>
```

A global loading indicator that covers the whole navigation belongs to the router's navigation guards or Data Loaders.

# Alternatives

- **Let the outer boundary observe loading in nested boundaries**, for example by forwarding the inner `pending` / `resolve` to the outer one. Not adopted. Local loading is best shown where it happens, and a global progress bar usually follows navigation. Applications that want aggregation disagree on which loads count, such as the initial render, failures and boundaries deactivated by `<KeepAlive>`, so there is no natural default. A wrapper component covers it, see "Nested boundaries".
- **Look through slot outlets when determining the root**, so that `<Suspense><slot /></Suspense>` can become pending again ([vuejs/core#5247](https://github.com/vuejs/core/issues/5247)). Not adopted. The renderer would have to look through the outlet to find the root, and a wrapper component gets the same result with a prop or `<slot :key>`.
- **Render several sibling nodes as one group root** ([vuejs/core#3795](https://github.com/vuejs/core/issues/3795)). Not adopted. The nodes share no `key`, so the group could never be replaced and only the initial render would wait. That differs from the rule for a single root and would confuse users. Wrap the nodes instead.
- **Let loading below the root start a new pending cycle**, so that the outer boundary shows its fallback again. Not adopted. The 3.0 design removed this on purpose, because local loading inside a page would replace the displayed page with the fallback. A local `<Suspense>` covers it.
- **Hide the previous content instead of unmounting it** while the fallback is displayed. Not adopted, because it needs a new prop and a hidden state.
- **Special handling for updates inside the previous content while the boundary waits**, such as running its post-render work as usual, leaving its new async dependencies out of the cycle, or holding a nested boundary's root replacement and performing it on switch-back. Not adopted. Switching to the new content means discarding the previous content, so those updates rarely matter. The wait is short in most applications, and an update of the previous content during the wait is an edge case in itself.
- **Freeze the previous content while pending.** Not adopted. Vue has no state forking, and the previous content must stay interactive. To keep new state out of the previous content, pass immutable values or snapshots as props.
- **Imperative APIs for reading the nearest boundary's state from a descendant (`useSuspense()`) or registering an async dependency (`waitFor()`).** Not adopted. The component that renders a boundary reads its state through a template ref, and a descendant that reads its nearest boundary needs a design of its own. A child component with `async setup()` can represent the asynchronous work while taking part in the existing error-handling and SSR behavior.
- **Expose the pending state through `v-model:pending` or a slot prop.** Not adopted. `v-model` implies that the parent can write the state, and a slot prop is only visible inside the boundary, while the state is usually needed next to it.
- **Loading and error options on components with `async setup()`**, like those of `defineAsyncComponent`. Not adopted, because a local `<Suspense>` with `#fallback` and `#error` slots provides the same states.
- **Default `timeout` of 0.** Not adopted. With a `#fallback` slot, it would replace the previous content right after a root replacement and break the page transitions that rely on keeping it.
- **A separate `#timeout` slot for a "taking longer than expected" message.** Not adopted, because a component in the `#fallback` slot can show that message after a delay.

# Adoption strategy

This RFC ships in a minor release, which also removes the experimental flag. `#error`, `@error` and `retry` only add API. Everything else in this RFC describes current behavior, except the changes below:

| Scenario                                                                                                                             | Today                                                                                                                                                                                                 | This RFC                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Events of a synchronous first render**: the default slot has no async dependency, or `<KeepAlive>` re-enters a cached `<Suspense>` | `resolve` is emitted without a preceding `pending`                                                                                                                                                    | `pending` is emitted first, then `resolve`, in the same render                                                            |
| **Events during hydration**                                                                                                          | `resolve` is emitted once the dependencies found during hydration settle, without a preceding `pending`                                                                                               | `pending` is emitted when hydration begins, `resolve` once the dependencies settle                                        |
| **Event order of a first render with async dependencies**                                                                            | `pending` is emitted after the default slot has been rendered; with nested boundaries the inner `pending` therefore comes before the outer one                                                        | `pending` is emitted before the default slot is rendered; the outer `pending` comes first                                 |
| **`fallback` event without a `#fallback` slot**, on a first render with async dependencies                                           | `fallback` is emitted although there is nothing to show                                                                                                                                               | `fallback` is not emitted                                                                                                 |
| **`fallback` event of a `suspensible` inner boundary** inside the new content of its pending parent                                  | the inner `fallback` is emitted and the fallback content is rendered in memory                                                                                                                        | neither happens                                                                                                           |
| **Async component created inside displayed content after the boundary has resolved**, for example a section expanded on demand       | the boundary takes it over: an empty comment is rendered while it loads, and its `loadingComponent`, `delay` and `timeout` are ignored ([vuejs/core#6482](https://github.com/vuejs/core/issues/6482)) | it loads on its own and shows its `loadingComponent`, as without `<Suspense>`                                             |
| **`timeout` without a `#fallback` slot** elapses after a root replacement                                                            | the previous content is removed and nothing is displayed until the new content is ready; `fallback` is emitted ([vuejs/core#3986](https://github.com/vuejs/core/issues/3986))                         | the previous content stays until the new content is ready; `timeout` has no effect and `fallback` is not emitted          |
| **`async setup()` without a `<Suspense>` ancestor**                                                                                  | the component never renders: an empty comment stays in its place, and development warns                                                                                                               | the component renders once its setup succeeds, with an empty comment holding its place until then; the warning is removed |
| **`onUnmounted` of a component that was never displayed**: removed by `v-if` while the boundary waits                                | `onUnmounted` runs when the new content is displayed, although `onMounted` never did                                                                                                                  | `onUnmounted` does not run; use `onScopeDispose()` for cleanup that must happen anyway                                    |
| **Template ref on `<Suspense>`**                                                                                                     | resolves to the root node of the displayed content; it is only updated when the component rendering the boundary re-renders, so once the boundary resolves on its own it can point at a removed node  | resolves to an object with a reactive `pending`, the same for the whole life of the boundary                              |

Check existing code for the following:

- `@pending` now also fires on synchronous first renders, on `<KeepAlive>` re-entry and when hydration begins. On a synchronous render, a loading flag toggled by `@pending` / `@resolve` is set and cleared in the same render. During hydration the flag stays set until the dependencies settle. Code that counts pending boundaries keeps working.
- To wait for an async component that appears inside displayed content after the boundary has resolved, wrap it in its own `<Suspense>`.
- To clear the previous content on `timeout` without showing anything, add an empty `<template #fallback />`.
- `onUnmounted()` only runs for components that were displayed. Move the cleanup of resources acquired in `setup()` from `onUnmounted()` to `onScopeDispose()`, which also runs for a component removed before it was displayed.
- A template ref on `<Suspense>` no longer gives a DOM node, so put the ref on the content instead. A search of public code on GitHub found no ref on `<Suspense>`.

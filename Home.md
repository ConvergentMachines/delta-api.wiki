# Observer API Docs

**[Project](https://github.com/webqit/observer) • [Motivation](https://github.com/webqit/observer#motivation) • [Overview](https://github.com/webqit/observer#an-overview) • [Polyfill](https://github.com/webqit/observer#the-polyfill) • [Discusions](https://github.com/webqit/observer/discussions) • [Issues](https://github.com/webqit/observer/issues)**

## Description

A simple set of functions for intercepting and observing JavaScript objects and arrays.

## An Overview

As an improvement over its original form - [`Object.observe()`](https://web.dev/es7-observe/), the object observability API is being re-imagined!

Whereas the previous API lived off the global "Object" object, the new idea is to have it on the global "Reflect" object as if being one of the missing pieces in a puzzle! (This is subject to whether everything considered here still falls within the scope of the Reflect API.) But that's just one of two possibilitis considered! The other is to have it on a new Reflect-like object called `Observer`, which is, this time, a fully-featured metaprogramming API!

While that unfolds, a prototype of the Observer API exists today as `Observer`, featuring a superset of each Reflect method in addition to other specialized APIs. Much of the code here is based on this `Observer` namespace.

| Observer API    | Reflect API |
| -------- | ------- |
| `apply()`  | `apply()`    |
| `construct()`  | `construct()`    |
|  |           |
| `observe()`  | `-`    |
|  |          |
| `set()`  | `set()`    |
| `setPrototypeOf()`  | `setPrototypeOf()`    |

Being fully compatible with the Reflect API, the Observer API can be used today as a drop-in replacement for Reflect.

To begin, here's the `observe()` method:

└ Signatures

```js
// Observe all properties
Observer.observe(object, callback);
```

```js
// Observe a list of properties
Observer.observe(object, [ propertyName, ... ], callback);
```

```js
// Observe a value
Observer.observe(object, propertyName, inspect);
```

└ Handler

```js
function callback(mutations) {
  mutations.forEach(inspect);
}
```

```js
function inspect(m) {
  console.log(m.type, m.key, m.value, m.oldValue, m.isUpdate);
}
```

From here, additional features become necessary!

## Featuring AbortSignals

Instead of an `.unobserve()` method, an [`AbortController`](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) is returned by default for unsubscribing an observer.

```js
const abortController = Observer.observe(object, callback);
```

└ You stop observing at any time by calling `abort()` on the returned *abortController*:

```js
// Remove listener
abortController.abort();
```

└ And you can provide your own [Abort Signal](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal) instance:

```js
// Providing an AbortSignal
const abortController = new AbortController;
Observer.observe(object, callback, { signal: abortController.signal } );
```

```js
// Abort at any time
abortController.abort();
```

└ This is especially useful for aborting multiple observers at a go! (Compare [abortable `fetch()`](https://developer.mozilla.org/en-US/docs/Web/API/fetch#signal), [abortable event listeners](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#signal), and maybe [Mass Proxy Revocation](https://github.com/tc39/proposal-mass-proxy-revocation))

In addition to returning an `AbortController`, the emitter also passes in an auto-generated `AbortSignal` to listeners as a lifecyle flag. This signal automatically *aborts* at the listener's "next turn", and that makes it possible to tie child observers to a parent listener's lifecycle!

**-->** Leverage "AbortSignal-cascading" to tie child observers to parent observer's lifecycle:

```js
// Parent
const abortController = Observer.observe(object, (mutations, flags) => {

    // Child 1
    Observer.observe(object, callback, { signal: flags.signal } ); // <<<---- AbortSignal-cascading

    // Child 2
    Observer.observe(object, callback, { signal: flags.signal } ); // <<<---- AbortSignal-cascading

});
```

└ *"Child listeners" get automatically aborted at parent's "next turn", and at parent's own abortion!*

## Featuring Path Observability

A much needed feature for `Object.observe()` was path observability! The void that leaving it out created required much boilerplate to fill. A few polyfills at the time (e.g. Polymer's [observe-js](https://github.com/googlearchive/observe-js)) took that to heart. And that should certainly have a place in the new API!

This time, instead of following a string-based "path" approach - `level1.level2` - a path is represented by an array - a `Path` array instance:

```js
const path = Observer.path('level1', 'level2');
```

An array allows us to support property names that themselves have a dot in them. And by using Observer's `Path` array instance, we are able to distinguish between normal "property list" array - as seen earlier - and actual "path" array.

The idea here is to observe "the value" at a path in a given tree:

```js
// A tree structure that satisfies the path above
const object = {
  level1: {
    level2: 'level2-value',
  },
};
```

```js
function inspectPath(m) {
  console.log(m.type, m.path, m.value, m.isUpdate);
}
```

```js
Observer.observe(object, path, inspectPath);
```

```js
object.level1.level2 = 'level2-new-value';
```

<details><summary>Console</summary>

| type | path | value | isUpdate |
| ---- | ---- | ----- | -------- |
| `set` | [ `level1`, `level2`, ] | `level2-new-value` | `true` |

</details>

And well, the initial tree structure can be whatever:

```js
// A tree structure that is yet to be built
const object = {};
```

```js
const path = Observer.path('level1', 'level2', 'level3', 'level4');
Observer.observe(object, path, inspectPath);
```

Now, any operation that changes what "the value" at the path resolves to - either by tree extension or tree truncation - will fire our listener:

```js
object.level1 = { level2: {}, };
```

<details><summary>Console</summary>

| type | path | value | isUpdate |
| ---- | ---- | ----- | -------- |
| `set` | [ `level1`, `level2`, `level3`, `level4`, ] | `undefined` | `false` |

</details>

Meanwhile, this next one completes the tree, and the listener reports a value at its observed path:

```js
object.level1.level2 = { level3: { level4: 'level4-value', }, };
```

<details><summary>Console</summary>

| type | path | value | isUpdate |
| ---- | ---- | ----- | -------- |
| `set` | [ `level1`, `level2`, `level3`, `level4`, ] | `level4-value` | `false` |

</details>

If you were to find the exact point at which mutation happened in the path in an audit trail, use the event's `context` property to inspect the parent event:

```js
let context = m.context;
console.log(context);
```

And up again one level until the root event:

```js
let parentContext = context.context;
console.log(parentContext);
```

And you can observe trees that are built *asynchronously*! Where a promise is encountered along the path, further access is paused until promise resolves:

```js
object.level1.level2 = Promise.resolve({ level3: { level4: 'level4-new-value', }, });
```

### Array and Wildcard Segments

Whereas ordinary path expression like `[ 'level1', 'level2', 'level3', 'level4', ]` are used to observe "a bare property" at a path, it is possible to observe multiple properties at the same path - this time, using *array* segments and *wildcard* segements.

To observe multiple named properties at the same path, an *array* segment is used:

```js
const path = Observer.path('level1', 'level2', 'level3', [ 'level4_a', 'level4_b' ]);
Observer.observe(object, path, mutations => {
  // Argument #1 is a mutations "array" now
  mutations.forEach(inspectPath);
});
```

To observe all properties at a path, the [*`Infinity`*](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Infinity) global property is used:

```js
const path = Observer.path('level1', 'level2', 'level3', Infinity);
Observer.observe(object, path, mutations => {
  // Argument #1 is also a mutations "array" now
  mutations.forEach(inspectPath);
});
```

And *array* and *wildcard* segments can be employed at any point in the path:

```js
const path = Observer.path('level1', 'level2', Infinity, 'level4');
Observer.observe(object, path, (m) => {
  // Argument #1 is a mutation "object"
  inspectPath(m);
});
```

## Featuring Reflect API Supersets

In the original `Object.observe()` API, observability worked with literal operators:

```js
object.property = value;
delete object.property;
```

Which themselves have their respective programmatic equivalent:

```js
Reflect.set(object, 'property', value);
Reflect.deleteProperty(object, 'property');
```

This remains the goal for this proposal!

But while this is how mutations naturally happen, you may soon begin to want more from an "event-based" communication model that the whole idea really represents!

For example, how do your observers know who made a particular mutation? That detail isn't obvious in how mutations naturally happen as seen above. But how about making that detail possible via the `Reflect.set()` version?

That and more are the kind of questions that the programmatic equivalents we have of Reflect can answer!

The Observer API is thus further designed to feature the same Reflect APIs as part of the idea, this time, with a few additional parameters for advanced usecases!

### An "Options" Parameter On Each Method

Each method now supports an `options` parameter for passing in additional details!

**-->** Pass some custom detail - an arbitrary value - to observers via an `options.detail` property:

```js
// A set operation with detail
Reflect.set(object, 'property', value, { detail: 'Certain detail' });
```

└ Observers recieve this detail on their `mutation.detail` property:

```js
// An observer that works with detail
Observer.observe(object, 'property', m => {
    console.log( 'A mutation has been made with detail:' + m.detail );
});
```

**-->** Get a value from a property using same detail:

```js
const value = Observer.get(object, 'property', { detail: 'Certain detail' });
```

└ Traps (which we'll be coming to shortly) recieve this detail on their `operation.detail` property:

```js
// A trap that works with detail
Observer.intercept(object, {
  get: (operation, prevState, nextTrap) => {
    console.log( 'A read operation is being made with detail:' + operation.detail );
    return nextTrap(value);
  },
});
```

### A "Callback" Parameter On the `.get()` Method

The `.get()` method now supports a "callback" parameter to support "read" operations on *asynchronous* data structures without needing a different API!

**-->** Get a value from a property using a callback:

```js
Observer.get(object, 'property', value => {
  console.log(value);
});
```

└ Stay subscribed to updates on that property using the `options.live` parameter - wherein the `.observe()` method is automatically employed under the hood:

```js
Observer.get(object, 'property', value => {

  console.log(value);

}, { live: true }); // <----- THIS FLAG: live
```

**-->** Get a value from a path:

```js
const value = Observer.get(object, Observer.path('level1', 'level2'));
```

└ Optionally stay subscribed!

### Others

+ *The section "[Timing and Batching](#timing-and-batching)" below covers some more!*

------------

**Note** that, coincidentally, observability over literal operators comes as a limitation for current implementation. Here, observability works only with mutations made via mutation methods:

```js
Observer.set(object, 'property', value);
Observer.deleteProperty(object, 'property');
Observer.defineProperty(object, 'property', {});
```

But it remains possible to still have a dot syntax over that via proxies and accessors:

```js
const obj = new Proxy(object, {
  set(target, key, value) {
    Observer.set(target, key, value); // Observable by Object.observe()
  }
});
obj.property = value;
```

And the implementation goes further to offer a utility method for creating proxies that automatically use the relevant mutation method to forward calls to `Observer.observe()` as above:

```js
const obj = Observer.proxy(object);
obj.property = value;
```

And along with that, a utility method for creating *accessors* that automatically use the relevant mutation method to forward calls to `Observer.observe()`:

```js
Observer.accessorize(object, [ 'property' ]);
object.property = value;
```

This way, any fashion of a syntax becomes easy!

------------

## Featuring Traps

There exists a great sense of symmetry in design between the [Reflect](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect) API and [Proxy traps](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy#handler_functions)! For every Reflect operator, there is a Proxy trap of the same name:

| Reflect API    | Proxy Trap |
| -------- | ------- |
| `apply()`  | `apply() {}`    |
| `construct()`  | `construct() {}`    |
|          |               |
| `set()`  | `set() {}`    |
| `setPrototypeOf()`  | `setPrototypeOf() {}`    |

What isn't so symmetric is how Proxy traps don't complement Reflect operators at the same operational level! **Whereas Reflect methods (operators) are _universally-operational_** - i.e. works at the object level universally, **Proxy traps are _wrapper-scoped_** - i.e. works at the *wrapper* level and sees just the interactions routing through the specific wrapper!

Given the problematic nature of tracking wrappers<sup><code>[<a href="#issue-29">#29</a>]</code></sup> for code that needs to observe actual objects, for which `Object.observe()` returns today, how about extending the boxes being checked by the Observer API to the whole concept of traps?

This could come as an `intercpt()` method on the <del>Reflect</del> Observer object, where the "operators" themselves already exist! And that completes the symmetry between "operators" and "traps"!

```js
Observer.intercept(object, {
  construct: trap,
  apply: trap2,
});
Observer.construct(object);
Observer.apply(object, args);
```

This time, unlike the case with proxy traps, the design allows multiple parts of the codebase to register their own traps (just like `Object.observe()`). Multiple traps then form a pipeline, or middleware pattern, wherein a trap takes responsibility to call the next.

```js
Observer.intercept(object, {
  set: (operation, prevState, nextTrap) => {
    if (operation.key === 'url' && prevState !== true) {
      operation.value = operation.value.toLowerCase();
      return nextTrap(); // Call next trap if exists or defer to default handling
    }
    return nextTrap(); // Call next trap if exists or defer to default handling
  },
});
```

At the end of the day, a developer has one complete tool:

**-->** for **observing mutations** - i.e. observing `set`, `deleteProperty`, `defineProperty` operations, after they've just happened.

```js
Observer.observe(object, mutations => {
  mutations.forEach(m => {
    console.log(m.type, m.key, m.value, m.oldValue, m.isUpdate);
  })
});
```

> This being a non-usecase for "proxy-like" interceptions, yet for which proxies were the only way - a distinction rightly underscored [in prior discussion](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024638.html).

**-->** for **intercepting/trapping operations** - i.e. taking charge of operations and controlling how they happen.

```js
Observer.intercept(object, {
  get: (operation, prevState, nextTrap) => { ... },
  set: (operation, prevState, nextTrap) => { ... },
});
```

> This being the usecase for "proxy-like" interceptions, but not necessarily proxies; being also what completes the picture for requests like [Steve's](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024667.html) [[+](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024672.html)] from the Knockout.js team in prior discussion.

And  when it's time to really work with proxies, proxies:

**-->** for when you need to "pose" a specific interface, or many of such, over an object for certain actors, and where "identity" isn't a concern!

## Timing and Batching

The original `Object.observe()` API followed [a turn-based processing model](https://web.dev/es7-observe/#notifications), wherein changes were delivered at "end of the turn" - asynchronously! In contrast, this new API is designed to be **default-sync** and **optionally-async**! This isn't in ignorance of [prior design discussion](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024639.html), but a decision to solve for *the most common usage scenarios* - and not "screw up 
[that] in annoying ways"! (Prior design was *entirely unusable* for anything "sync"!)

What about the concerns shared previously? Here's like a summary and a way to think about the problem:

**-->** "DOM Mutation Events were a disaster being that listeners were fired 'during/before the actual mutation', but 'happens so often, and so widely' that the initial browser operation gets invalidated from running user code."<sup><code>[<a href="https://mail.mozilla.org/pipermail/es-discuss/2012-August/024645.html">↗</a>]</code></sup>

> On the contrary, listeners around `Object.observe()` didn't need to be called **before** actual operation!

**-->** "Synchronous doesn't actually exist!??? Where multiple listeners exist for an event, new mutations could be made by any running listener and subsequent listeners don't get to see that."<sup><code>[<a href="https://mail.mozilla.org/pipermail/es-discuss/2012-August/024644.html">↗</a>]</code></sup>

> Well, the same problem, if at all, would also exist for an "end of turn" model, as listeners are still unrolled **synchronously**<sup><code>[<a href="https://mail.mozilla.org/pipermail/es-discuss/2012-August/024652.html">↗</a>]</code></sup>, being just at "end of turn"!
>
> Also, any such changes that happen while a listener runs (child events) should *naturally* apply recursively - i.e. trigger their own associated listeners - before the running listener returns! (This is just how anything works!) So, the idea of "here are all the changes since the last time you were invoked"<sup><code>[<a href="https://mail.mozilla.org/pipermail/es-discuss/2012-August/024655.html#:~:text=%22here%20are%20all%20the%20changes%20since%20the%20last%20time%20you%20were%20invoked%22">↗</a>]</code></sup> now *correctly* becomes "here's a child event", then "here's the parent event that was being fired" - all synchronously! And when you think of it, "child events" being received as child events [is just clearer](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024661.html#:~:text=the%20async%20model%20is%20clearer) and has more *timing* significance to any code than a flattened events list that no one can make sense of!
>
> Yet, as an improvement in the new API, **records can optionally be received live** wherein current running listener has their child events injected! (Intriguing?)

Here's the new sync model in action, with details in the comments:

**-->** "Own recursions" are default-ignored:

```js
// Event
object.prop = 'initial-value';
```

```js
// Runs once
Observer.observe(object, [ 'prop' ], mutations => {
  object.prop = 'recurse-value-a'; // Recurse attempt a
  console.log('total:', mutations.length); // 1
});
```

```js
// Runs twice
// >> first for 'recurse-value-a' in previous listener
// >> then for 'initial-value'
Observer.observe(object, [ 'prop' ], mutations => {
  object.prop = 'recurse-value-b'; // Recurse attempt b
  console.log('total:', mutations.length); // 1 ('recurse-value-a') * 1 ('initial-value')
});
```

**-->** Records can be optionally made "live" (having "own recursions" injected):

```js
// Event
object.prop = 'initial-value';
```

```js
// Runs once... but...
Observer.observe(object, [ 'prop' ], mutations => {
  object.prop = 'recurse-value-a'; // Recurse attempt a
  console.log('total:', mutations.length); // 2 ('initial-value' + 'recurse-value-a')

  // Child observer
  Observer.observe(object, 'prop', mutations2 => {
    object.prop = 'recurse-value-a-plus'; // Recurse attempt a-plus
    console.log('total-2:', mutations2.length); // 1 ('recurse-value-b')
  });

  object.prop = 'recurse-value-b'; // Recurse attempt b
  console.log('total:', mutations.length); // 4 ('initial-value' + 'recurse-value-a' + 'recurse-value-b' + 'recurse-value-a-plus')

}, { recursions: 'inject' } ); // <------ THIS FLAG
```

**-->** "Own recursions" can be *requested* for manual handling:

```js
// Event
object.prop = 'initial-value';
```

```js
// Runs once... but...
Observer.observe(object, [ 'prop' ], mutations => {
  // Manual handling
  if (mutations[0].value === 'recurse-value-a') return;

  object.prop = 'recurse-value-a'; // Recurse attempt a
  console.log('total:', mutations.length); // 1 ('initial-value')
}, { recursions: 'force-sync' } ); // <------ THIS FLAG
```

**-->** "Own recursions" can be *requested* for manual handling - but at "end of *own* turn":

```js
// Event
object.prop = 'initial-value';
```

```js
// Runs once... but...
Observer.observe(object, [ 'prop' ], async mutations => {
  // Manual handling
  if (mutations[0].value === 'recurse-value-a') return;

  await Promise.resolve();

  object.prop = 'recurse-value-a'; // Recurse attempt a
  console.log('total:', mutations.length); // 1 ('initial-value')
}, { recursions: 'force-async' } ); // <------ THIS FLAG
```

This helps developers gain the needed control over what's happening in their application. Generally, the new *sync* design has the same userland case as the *sync* processing model of proxy traps, accessors, DOM events, etc. Anything that will be misused will be misused, and that isn't an "Observer API" thing!

```js
(function recurse() {
  recurse();
})()
```

That said, solving for *async* scenarios isn't excluded in the design! Enter **batching**! ([See API](https://github.com/webqit/observer#concept-batch-mutations) for details!)

## Putting It All Together

<!--

+ [current value](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024568.html), [2](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024567.html), [3](https://mail.mozilla.org/pipermail/es-discuss/2012-August/024568.html)

-->

**A unifying API** over *related but disparate* things like `Object.observe()`, [Reflect](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect) APIs, and the "traps" API!

| Observer API | Reflect API | Trap |
| -------------- | ------------ | ----------- |
| `apply()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/apply)   | ✓    | `apply() {}` |
| `batch()` [↗](https://github.com/webqit/observer#concept-batch-mutations)   | `×`   | `-` |
| `construct()`  [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/construct)  | ✓    | `construct() {}` |
| `defineProperty()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/defineProperty)   | ✓    | `defineProperty() {}` |
| `deleteProperty()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/deleteProperty)   | ✓    | `deleteProperty() {}` |
| `get()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/get)   | ✓    | `get() {}` |
| `getOwnPropertyDescriptor()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/getOwnPropertyDescriptor)        | ✓    | `getOwnPropertyDescriptor() {}`     |
| `getPrototypeOf()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/getPrototypeOf)  | ✓    | `getPrototypeOf() {}` |
| `has()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/has)   | ✓    | `has() {}` |
| `intercept()`[↗](https://github.com/webqit/observer#method-observerintercept)   | `×`   | `-` |
| `isExtensible()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/isExtensible)   | ✓    | `isExtensible() {}` |
| `observe()` [↗](https://github.com/webqit/observer#method-observerobserve)   | `×`  | `-` |
| `ownKeys()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/ownKeys)   | ✓    | `ownKeys() {}` |
| `path()` [↗](https://github.com/webqit/observer#concept-paths)   | `×`   | `-` |
| `preventExtensions()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/preventExtensions)   | ✓    | `preventExtensions() {}` |
| `set()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/set)   | ✓    | `set() {}` |
| `setPrototypeOf()` [↗](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Reflect/setPrototypeOf)   | ✓    | `setPrototypeOf() {}` |
| . | . | . | . |
| `accessorize()` [↗](https://github.com/webqit/observer#:~:text=enable%20reactivity%20on%20specific%20properties%20with%20literal%20object%20accessors%20-%20using%20the%20observer.accessorize()%20method)   | `×`  | `-` |
| `proxy()` [↗](https://github.com/webqit/observer#:~:text=enable%20reactivity%20on%20arbitray%20properties%20with%20proxies%20-%20using%20the%20observer.proxy()%20method)   | `×`  | `-` |

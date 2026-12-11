# Options API

<!-- Source: github.com/vuejs-ai, vue-options-api-best-practices 2.0.0, MIT -->

Vue.js Options API best practices, TypeScript integration, and common gotchas.

## TypeScript
- Need to enable TypeScript type inference for component properties → See [ts-options-api-use-definecomponent](ts-options-api-use-definecomponent.md)
- Enabling type safety for Options API this context → See [ts-strict-mode-options-api](ts-strict-mode-options-api.md)
- Using old TypeScript versions with prop validators → See [ts-options-api-arrow-functions-validators](ts-options-api-arrow-functions-validators.md)
- Event handler parameters need proper type safety → See [ts-options-api-type-event-handlers](ts-options-api-type-event-handlers.md)
- Need to type object or array props with interfaces → See [ts-options-api-proptype-complex-types](ts-options-api-proptype-complex-types.md)
- Injected properties missing TypeScript types completely → See [ts-options-api-provide-inject-limitations](ts-options-api-provide-inject-limitations.md)
- Complex computed properties lack clear type documentation → See [ts-options-api-computed-return-types](ts-options-api-computed-return-types.md)

## Methods & Lifecycle
- Methods aren't binding to component instance context → See [no-arrow-functions-in-methods](no-arrow-functions-in-methods.md)
- Lifecycle hooks losing access to component data → See [no-arrow-functions-in-lifecycle-hooks](no-arrow-functions-in-lifecycle-hooks.md)
- Debounced functions sharing state across component instances → See [stateful-methods-lifecycle](stateful-methods-lifecycle.md)

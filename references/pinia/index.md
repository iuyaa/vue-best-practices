# Pinia stores

<!-- Source: github.com/vuejs-ai, vue-pinia-best-practices 1.0.0, MIT -->

Pinia best practices, common gotchas, and state management patterns.

## Store Setup
- Getting "getActivePinia was called" error at startup → See [pinia-no-active-pinia-error](pinia-no-active-pinia-error.md)
- Setup stores missing state in DevTools or SSR → See [pinia-setup-store-return-all-state](pinia-setup-store-return-all-state.md)

## Reactivity
- Store destructuring stops updating UI reactively → See [pinia-store-destructuring-breaks-reactivity](pinia-store-destructuring-breaks-reactivity.md)
- Store methods lose context in template calls → See [store-method-binding-parentheses](store-method-binding-parentheses.md)

## State Patterns
- Filters reset on refresh or can't be shared → See [state-url-for-ephemeral-filters](state-url-for-ephemeral-filters.md)
- Building production app without DevTools or conventions → See [state-use-pinia-for-large-apps](state-use-pinia-for-large-apps.md)

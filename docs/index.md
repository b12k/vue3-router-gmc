# Vue 3 Router - Get Matched Components

Find which Vue Router components will enter, leave or stay during navigation.

## Getting started

```sh
pnpm add @b12k/vue3-router-gmc
```

## Usage

```ts
import { getMatchedComponents } from '@b12k/vue3-router-gmc';

router.beforeEach(async (to, from) => {
  const { entering, leaving, staying } = await getMatchedComponents(to, from);
});
```

Results include matched route records and named views. Components are compared by definition identity.

## Reference

See the [project README](https://github.com/b12k/vue3-router-gmc#readme) for the complete usage and configuration reference.

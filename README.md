# Togglekit

A TypeScript feature flag evaluator that tells you **which rule made the decision**. Try the same flag with two plans, then inspect the result before connecting a service or adding a React provider.

## Run the evaluator

Use Node.js 20 or newer and pnpm 8.15.0. From the repository root, install and build the evaluator.

```sh
pnpm --filter @togglekit/flags-core-ts install --frozen-lockfile --ignore-scripts
pnpm --filter @togglekit/flags-core-ts build
```

Run this in the same directory.

```sh
node <<'JS'
const { Evaluator } = require('./packages/flags-core-ts/dist/index.js')
const flags = new Evaluator({
  export: {
    key: 'export',
    defaultValue: false,
    rules: [{
      conditions: [{ attribute: 'plan', operator: 'eq', value: 'pro' }],
      value: true
    }]
  }
})
for (const plan of ['free', 'pro']) {
  const result = flags.evalBool('export', { userId: 'demo', attributes: { plan } })
  console.log(plan, result.value, result.reason)
}
JS
```

You should see `free false default` followed by `pro true rule_match`. For percentage rollouts, give the evaluator a stable user ID and inspect [the bucketing function](packages/flags-core-ts/src/rollout.ts).

## Choose an entry point

| Component | What you can inspect |
| --- | --- |
| [TypeScript core](packages/flags-core-ts/src/evaluator.ts) | Boolean and variant evaluation, targeting, rule ordering and reasons |
| [Node client](packages/flags-client-node/) | Fetching configuration and evaluating flags in a service |
| [Web client](packages/flags-client-web/) | Browser integration and [React hooks](packages/flags-client-web/src/react.tsx) |
| [API prototype](apps/api/src/) | Fastify routes for flags, configuration and evaluation, backed by SQLite |

The dashboard and Rust engine are unfinished. The example above uses TypeScript only. For a useful first change, add a targeting case to the [evaluator tests](packages/flags-core-ts/test/evaluator.test.ts) and run `pnpm --filter @togglekit/flags-core-ts test`.

## License

The original Togglekit code is available under the [MIT License](LICENSE). Third-party packages retain their own terms.

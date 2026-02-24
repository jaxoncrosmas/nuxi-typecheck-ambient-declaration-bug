# nuxi-typecheck-ambient-declaration-bug

Minimal reproduction of a bug where `nuxi typecheck` fails to resolve ambient 
type declarations in `server/types/` despite them being included in the 
TypeScript compilation.

## Setup
```bash
npm install
npx nuxi prepare
```

## Reproduce

Run the following commands and observe the difference in output:
```bash
# No errors
npx vue-tsc --noEmit

# No errors
npx vue-tsc --project .nuxt/tsconfig.server.json --noEmit

# TS2304: Cannot find name 'AuthenticatedUser'
npx nuxi typecheck
```

## Expected Behavior

`nuxi typecheck` should resolve the ambient declaration in 
`server/types/AuthenticatedUser.d.ts` without errors, consistent 
with the behavior of `vue-tsc` run directly.

## Environment

- nuxt: 4.3.1
- vue-tsc: 3.2.5
- node: 24.2.0
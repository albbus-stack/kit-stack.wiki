This is a list of all the available `bun` scripts, they all have prefixes indicating their category (excluding the dev, build and lint scripts):
* `db:`
* `lang:`
* `storybook:`
* `env:`
* `vercel:`

## Dev & Build scripts

```json
"dev": "bun db:generate && bun vite:dev",
"build": "bun lang:build && bun db:generate && bun vite:build",
```

## Drizzle scripts

```json
"db:generate": "bun with-env drizzle-kit generate:pg",
"db:push": "bun with-env drizzle-kit push:pg",
"db:studio": "bun with-env drizzle-kit studio",
```

## Inlang internationalization scripts

```json
"lang:build": "paraglide-js compile --project ./project.inlang.json",
"lang:studio": "bun x @inlang/cli open editor",
```

## Storybook dev & build scripts

```json
"storybook": "STORYBOOK=true storybook dev -p 6006 -s static",
"storybook:build": "STORYBOOK=true storybook build -s static",
"storybook:serve": "bun x serve storybook-static"
```

## Environment sync & check script

```json
"env:sync": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json",
```

## Vercel build script

```json
"vercel:build": "bun lang:build && bun db:push && bun vite:build",
```
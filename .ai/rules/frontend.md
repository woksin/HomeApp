---
applyTo: '**/*.ts,**/*.tsx,**/*.css'
paths:
    - '**/*.ts'
    - '**/*.tsx'
    - '**/*.css'
name: Frontend
description: TypeScript style, the Vite host layout, module aliases, Tailwind v4 tokens and the theming contract.
---

# Frontend

## Layout

| Path                               | What it is                                                                                                |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Source/Varde/.frontend/`          | the Vite host — config, entry points, styles, and the narrow `compile.mjs` Cratis-proxy diagnostic guard. |
| `Source/Varde/Components/`         | the design system: primitives, `CommandForm/` fields, `cn`, `styles`, one barrel `index.ts`               |
| `Source/Varde/DesignSystem/`       | `tokens.css`, `homePtPreset.ts` (retained PrimeReact-island pass-through), `useTheme.ts`, the provider    |
| `Source/Varde/Locales/`            | the string trees and `Strings.ts` — see [`localization.md`](localization.md)                              |
| `Source/Varde/<Module>/…/<Slice>/` | the generated proxy and the slice's own `.tsx`                                                            |

The host lives in a **dot directory on purpose**: no `*` or `**` glob matches a path segment
starting with `.`, so no wildcard anywhere in the repo can accidentally compile, lint or bundle the
host as application code. Every tool that must see it names `.frontend` literally — the Vite `root`,
the tsconfig `include`, the `@source` directives in `index.css`. Preserve that when adding tooling.

Four module aliases, and they are declared **twice** — in `.frontend/tsconfig.json` `paths` and in
`vite.config.ts` `resolve.alias`. `tsc` resolves through the first and Vite through the second, so a
mismatch type-checks clean and fails to bundle:

`Components` · `DesignSystem` · `Strings` (→ `Locales/Strings.ts`) · `Locales`

`resolve.dedupe` pins `@cratis/fundamentals`, `react`, `react-dom` and `react/jsx-runtime`. Two
copies of `@cratis/fundamentals` produce two `Guid` class identities, which silently breaks `Guid`
command serialization; duplicate React crashes hooks outright. Do not remove entries from it.

## TypeScript

- Strict mode, `strictNullChecks`, `noImplicitReturns`, ES2022 modules, `react-jsx`.
- Single quotes, 4-space indent, semicolons, 90-column print width (Prettier).
- `interface` for props and public shapes, `type` for unions and mapped types.
- No `any` — `@typescript-eslint/no-explicit-any` is an error. Reach for `unknown` and narrow.
- Prefer `undefined` to `null`. ⚠️ **This is a convention, not a gate.** `eslint-plugin-no-null` is
  imported and registered in `eslint.config.mjs:125`, and the `no-null/no-null` rule is **never
  switched on** — a planted `export const lintProbe = null;` passes `yarn lint` clean. This file
  claimed the plugin "is enabled", which was true of the import and false of the enforcement.
  ⚠️ Turning it on is a real change, and a **growing** one: this line said _fourteen files reference
  `null` today_ and the count is **41** hand-written `.ts`/`.tsx` files as of 2026-08-11. The
  enforcement half is still true — `no-null/no-null` appears in no `rules` block — but the sentence
  arguing "it is a small change" no longer does, and that half is the one somebody will act on. Until
  somebody does, treat it as a preference a reviewer enforces.
- Never `export default` except where a module genuinely _is_ one thing (`App`, the locale trees,
  `strings`).
- `import type { … }` for type-only imports.
- Decorators and metadata are on (`experimentalDecorators`, `emitDecoratorMetadata`) because the
  generated proxies use them; `reflect-metadata` is imported first in `index.tsx`.

## Styling

Tailwind v4, configured entirely in CSS. `index.css` imports Components tokens and structure,
`tailwindcss`, then `DesignSystem/tokens.css`, and declares its `@source` roots.

- **Every value comes from a `--home-*` token.** Never a hex colour, never a raw `px` for spacing or
  radius, never a hard-coded duration. The token families are `home-surface`, `home-text-*`,
  `home-border-*`, `home-primary-*`, `home-member-*`, `home-xp-*`, `home-coin-*`, `home-level-*`,
  `home-streak-*`, `home-done-*`, `home-due-*`, `home-overdue-*`, `home-locked-*`, `home-shadow-*`,
  `home-duration-*`.
- **Merge classes with `cn()`** from `Components/cn`, not string concatenation. It is
  `clsx` + a `tailwind-merge` extended with Varde's token families — the default config
  misclassifies `text-home-*`, `shadow-home-*` and `rounded-home-*`, and the resulting bugs
  (invisible button labels, un-clearable shadows) are invisible in source review. A fully static
  class string needs no `cn()`.
- **Never build a class name by interpolation.** Tailwind scans source with a regex at build time,
  so an interpolated class is never emitted — while the element inspector shows it applied, which is
  what makes this cost an hour every time.
- **Never `@apply`.** It moves styling out of the component, grows the stylesheet, and hides utility
  conflicts from `cn()`.
- A repeated class string becomes a constant in `Components/styles.ts` only when it is used in two
  or more components, is written entirely in tokens, and carries a one-line purpose comment.
  Anything bigger than a class string should be a component.

## Theming

Components 4 is renderer-independent. The host imports `@cratis/components/tokens` and
`@cratis/components/styles` for stable variables and structure, but deliberately omits the optional
baseline `theme`: `DesignSystem/useTheme` maps every `--cratis-*` colour and surface variable onto
Varde's own `--home-*` tokens. Per-component customization uses each component's typed `pt` parts;
the provider owns locale/messages, not renderer configuration.

PrimeReact remains only as a direct island behind `Components/NumberInput.tsx`.
`HomeComponentsProvider` gives that island its own `PrimeReactProvider` with
`{ unstyled: true, pt: homePtPreset, ripple: true }`. `homePtPreset` is PrimeReact-only and must not be
presented as a Components 4 theme. **No PrimeReact theme or Components baseline-theme stylesheet is
imported anywhere, and neither may be** — a baked theme ships literal colours that no Varde token can
override.

`DesignSystem/useTheme` applies `data-theme` and `data-surface` and injects the Cratis/Prime variable
bridge at module load, before React's first render. Importing the module is what boots the palette;
that import is not incidental.

## Gates

From the repository root:

```bash
yarn compile     # compile.mjs → tsc -b
yarn lint        # eslint
yarn test        # vitest
yarn build       # vite build → Source/Varde/wwwroot
```

`yarn compile` still runs TypeScript's solution build. `compile.mjs` exists because Arc 22.10.4
emits unused `@ts-expect-error` directives in generated proxies whose commands have client
validators. It ignores only TS2578 when the reported line is that directive and the file's first
line is Cratis's generator banner; every handwritten or different compiler diagnostic still fails.
Do not broaden that predicate. A TS2322/TS6133 mutation in `householdPageState.ts` has proved the
gate still goes red for real errors. Remove the wrapper when the generator stops emitting the
obsolete directive.

`wwwroot` is build output — never edit it, never commit a hand-written file into it. The build
clears it, so anything hand-placed disappears on the next run.

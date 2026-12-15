# React Unicons Monochrome

<a href="https://www.npmjs.com/package/@iconscout/react-unicons-monochrome"><img src="https://img.shields.io/npm/v/@iconscout/react-unicons-monochrome?style=flat-square&color=1a66f0" alt="npm version"></a>
<a href="https://www.npmjs.com/package/@iconscout/react-unicons-monochrome"><img src="https://img.shields.io/npm/dm/@iconscout/react-unicons-monochrome?style=flat-square" alt="npm downloads per month"></a>

290+ [Unicons](https://iconscout.com/unicons/monochrome-icons?utm_source=github&utm_medium=readme&utm_campaign=react-unicons-monochrome) Monochrome icons as React components, designed by [IconScout](https://iconscout.com/unicons?utm_source=github&utm_medium=readme&utm_campaign=react-unicons-monochrome). Each icon is a separate file, so you can import only the ones you use.

> Starting a new project? [`@iconscout/unicons`](https://github.com/Iconscout/unicons#react) has a React `UniIcon` component that covers every Unicons style, with TypeScript types. This package keeps working for existing apps.

Browse and search the icons on [iconscout.com/unicons](https://iconscout.com/unicons/monochrome-icons?utm_source=github&utm_medium=readme&utm_campaign=react-unicons-monochrome).

## Install

```bash
npm install @iconscout/react-unicons-monochrome
# or
yarn add @iconscout/react-unicons-monochrome
# or
pnpm add @iconscout/react-unicons-monochrome
```

## Usage

Import one icon by its file name, which keeps your bundle small:

```jsx
import UimReact from '@iconscout/react-unicons-monochrome/icons/uim-react'

export const App = () => <UimReact size="32px" />
```

Or import by name from the package:

```jsx
import { UimReact } from '@iconscout/react-unicons-monochrome'
```

File names are the icon names with a `uim-` prefix (`uim-react.js`), and component names are the same in PascalCase (`UimReact`).

### Props

| Prop | Default | |
|---|---|---|
| `size` | `'1em'` | Width and height, as a CSS length or a number of pixels |

The icon fills with `currentColor`, so set its colour with CSS `color` on the icon or a parent. Other props, such as `className`, `style` or `aria-label`, are passed to the `<svg>`. Each icon imports a small CSS file, so your bundler needs to handle CSS imports (Create React App, Vite and Next.js do).

## Unicons Pro

[Unicons Pro](https://iconscout.com/unicons?utm_source=github&utm_medium=readme&utm_campaign=react-unicons-monochrome) subscribers can install the Pro build of this package, with every Pro icon, from IconScout's private npm registry on Gemfury. It has the same package name, so your imports don't change.

1. **Get a token.** [Email us](mailto:support@iconscout.com?subject=Unicons%20Pro%20NPM%20token) from the email address on your IconScout account. Ask for a **Unicons Pro NPM token**: we generate a private Gemfury token for you. Treat it like a password.
2. **Point the `@iconscout` scope at the registry.** Add a `.npmrc` to your project:

   ```ini
   @iconscout:registry=https://npm-proxy.fury.io/iconscout/
   //npm-proxy.fury.io/iconscout/:_authToken=${ICONSCOUT_FURY_TOKEN}
   ```

   and set `ICONSCOUT_FURY_TOKEN` in your shell and CI. npm reads it from the environment, so the token never goes in the file. Don't commit a token.

3. **Install.** `npm install @iconscout/react-unicons-monochrome` (or `yarn add` / `pnpm add`) now gets the Pro build.

Every `@iconscout` package then installs through this registry: `@iconscout/unicons` comes as its Pro build too, and packages with no Pro build install as usual.

## Other Unicons packages

| Package | For |
|---|---|
| [`@iconscout/unicons`](https://github.com/Iconscout/unicons) | Every style: web font, SVG modules, React and Vue 3 `UniIcon`, TypeScript types |
| [`@iconscout/react-unicons`](https://github.com/Iconscout/react-unicons) | React, Line |
| [`@iconscout/react-unicons-solid`](https://github.com/Iconscout/react-unicons-solid) | React, Solid |
| [`@iconscout/react-unicons-thinline`](https://github.com/Iconscout/react-unicons-thinline) | React, Thin Line |
| [`@iconscout/vue-unicons`](https://github.com/Iconscout/vue-unicons) | Vue 2, Line |
| [`@iconscout/vue-unicons-solid`](https://github.com/Iconscout/vue-unicons-solid) | Vue 2, Solid |
| [`@iconscout/vue-unicons-thinline`](https://github.com/Iconscout/vue-unicons-thinline) | Vue 2, Thin Line |
| [`@iconscout/react-native-unicons`](https://github.com/Iconscout/react-native-unicons) | React Native, Line |

There is also the [Unicons Figma plugin](https://www.figma.com/community/plugin/1334018023334266887), and the [IconScout MCP server](https://iconscout.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=react-unicons-monochrome) for AI assistants.

## Request an icon

Missing an icon? [Open an issue in the Unicons repo](https://github.com/Iconscout/unicons/issues/new?title=Icon%20request%3A%20) with its name and what it should show.

## License

Unicons are free for personal and commercial use under the [IconScout Simple License](LICENSE). Attribution is appreciated but not required.

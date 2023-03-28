`canon-core` has many outdated dependencies, and we have decided to move our front-end stack away from a proprietary front-end framework in favor of a more widely adopted, supported, and updated framework (such as Next.js). This guide walks through the process of porting an already existing `canon-core` site to Next.js, and any pitfalls and caveats found along the way. We expect this guide to grow slowly over time, as more sites and features are ported to Next.js.

The initial impotus for this guide was to get around some critical package vulnerabilities in [Unlocking Knowledge](https://github.com/Datawheel/alphasights-site), a consulting project where the client's DevOps team will not host the site until all critical issues are addressed. Take a look at the before and after of running `npm audit` in that project:


|`canon-core`|`next`|
|:-:|:-:|
|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/audit-canon.png)|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/audit-nextjs.png)|

Futhermore, when looking at initial Lighthouse scores, things also improve fairly drastically. Here are the results for a simple homepage with no data before and after the port:

|`canon-core` homepage|`next` homepage|
|:-:|:-:|
|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/lighthouse-home-canon.png)|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/lighthouse-home-nextjs.png)|

Additionally, immediate improvements can be seen on pages with server-side rendered data and many visualizations (not a full `canon-cms` Profile, but close to it):

|`canon-core` data page|`next` data page|
|:-:|:-:|
|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/lighthouse-data-canon.png)|![](https://github.com/datawheel/company/raw/master/wiki/nextjs/lighthouse-data-nextjs.png)|

## Migration Steps
1. [Upgrade Node](#upgrade-node)
2. [Fix Dependencies](#fix-dependencies)
3. [Setup Files](#setup-files)
4. [Move Components](#move-components)
5. [Convert CSS](#convert-css)
6. [Update Routing](#update-routing)
7. [Fix D3plus](#fix-d3plus)
8. [Upgrade Redux](#upgrade-redux)
9. [Migrate Needs](#migrate-needs)

---

## Upgrade Node
`canon-core` is currently locked to Node v12, which reached end of life in April 2022 (no more security fixes). As of this writing the currently active LTS version is 16, and jumping to nextjs allows us to use this version.

### Docker

If your project uses Docker for deploying, you will need to update the `Dockerfile` to Node v16:

```Dockerfile
# starting point: an image of node-12
FROM node:16

# create the app directory inside the image
WORKDIR /usr/src/app

# install app dependencies from the files package.json and package-lock.json
# installing before transfering the app files allows us to take advantage of cached Docker layers
COPY package*.json ./

RUN npm install

# If you are building your code for production
# RUN npm ci --only=production

# transfer all the app files to the working directory
COPY ./ ./

# build the app
RUN npm run build

# start the app on image startup
CMD ["npm", "run", "start"]
```

The `build` and `start` scripts remain unchanged, so most of the build/deployment process is left untouched. You will also need to remove `index.js` from your `.dockerignore` file.

> Next.js Documentation: [Self-Hosting](https://nextjs.org/docs/deployment#self-hosting)

### Local Machine

When running the site locally, whether testing a production build or using `npm run dev` to live develop, you must be on version 16 of Node. If you currently need Node v12 installed for use with other `canon-core` sites, we suggest using `nvm` to switch between versions as needed (Node Version Manager). Install it using Homebrew:

```sh
brew install nvm
```

Then, use it to install a version of Node 16:

```sh
nvm install 16
```

You can then use `nvm use <version>` to switch between versions, with `system` allowing you to return back to your globally installed version (`nvm use system` or `nvm use 16`).

---

## Fix Dependencies

* Goodbye Canon: `npm uninstall @datawheel/canon-core`
* Hello Next: `npm i next react@latest react-dom@latest`

### Find Nested `canon-core` Dependencies

As a best practice, all libraries being used in an `import` statement in a project should be listed in that projects package.json dependencies. As canon was rapidly developed and used, many bad habits were formed by quickly importing nested dependencies from `canon-core` because "we knew they were there". Now that we do not have `canon-core` installed, we need to identify all missing dependencies that were being imported this way. As you progress through this migration, you will continually find a few small dependencies to add along the way. As a starting point, some commone examples are:

* `@blueprintjs/core`
* `react-redux`
* `axios`
* `classnames`

### React Table

`react-table` is not currently compatible with the latest version of React. You will have to upgrade `react-table` to the latest version, which is a substantial refactor (guide coming soon).

---

## Setup Files

### env vars

* Replace all instances of `CANON_CONST_` with `NEXT_PUBLIC_`
* make sure all usages are inline (and not using object destructures)

🛑 **Incorrect Import** 🛑
```js
const {CANON_CONST_TESSERACT} = process.env;
```

✅ **Correct Import** ✅
```js
const NEXT_PUBLIC_TESSERACT = process.env.NEXT_PUBLIC_TESSERACT;
```

> Next.js Documentation: [Environment Variables](https://nextjs.org/docs/basic-features/environment-variables)

### .gitignore

We need to add the new `.next` directory to `.gitignore`, and remove these old `canon-core` specific directories and files:
```Dockerfile
# these static files will be generated on build
**/static/assets
**/static/reports
**/*.bundle.js
```

A simple example of a `.gitignore` should look something like this:

```Dockerfile
npm-debug.log*
.DS_Store

# node modules should never be synced with git
node_modules

# nextjs build files
.next

# environment variable files for autoenv and direnv
.env
.envrc

# docker files
dockerfiles/nginx/certs/*
dockerfiles/nginx/conf.d/default.conf

# pm2 ecosystem config
ecosystem.config.js

```

### package.json

We need to update our "scripts" in `package.json` to point to the new `nextjs` scripts:
```json
  ...
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  ...
```

> Next.js Documentation: [CLI](https://nextjs.org/docs/api-reference/cli)

### .eslintrc

Next.js comes with some fairly strict/opinionated linting by default, and if you were previously using the linting provided by `@datawheel/eslint-config`, then you will need to combine the two by creating a small `.eslintrc` file the root directory:

```json
{
  "extends": [
    "@datawheel",
    "next"
  ]
}
```

> Next.js Documentation: [ESLint](https://nextjs.org/docs/basic-features/eslint)


### helmet.js

The default `<head>` values stored in `app/helmet.js` need to be migrated to JSX and use the `Head` component exported from `next/head`. Most commonly this means merging these defaults with an already existing `HelmetWrapper` type of component. Here is an example:

```jsx
import React from "react";
import {useRouter} from "next/router";
import Head from "next/head";

const HelmetWrapper = ({info = {}}) => {
  const baseUrl = process.env.NEXT_PUBLIC_BASE_URL;

  const router = useRouter();
  const {pathname} = router;

  const defaults = {
    title: info?.title ? `${info?.title}` : "Unlocking Knowledge",
    desc: info?.desc ?? "A journey to the heart of knowledge.",
    img: info?.img ?? `${baseUrl}/images/share/unlocking-knowledge.png`,
    url: `${baseUrl}${pathname}`,
    locale: "en"
  };

  return (
    <Head>

      <title>{defaults.title}</title>

      <meta httpEquiv="X-UA-Compatible" content="IE=edge" />
      <meta name="viewport" content="width=device-width, initial-scale=1" />
      <meta name="mobile-web-app-capable" content="yes" />
      <meta name="apple-mobile-web-app-capable" content="yes" />
      <meta name="apple-mobile-web-app-status-bar-style" content="black" />
      <meta name="apple-mobile-web-app-title" content={defaults.title} />

      <meta name="title" content={defaults.title} />
      <meta name="description" content={defaults.desc} />

      <meta name="twitter:title" content={defaults.title} />
      <meta name="twitter:description" content={defaults.desc} />
      <meta name="twitter:image" content={defaults.img} />
      <meta name="twitter:card" content="summary_large_image" />

      <meta property="og:title" content={defaults.title} />
      <meta property="og:description" content={defaults.desc} />
      <meta property="og:locale" content={defaults.locale} />
      <meta property="og:url" content={defaults.url} />
      <meta property="og:image" content={defaults.img} />

    </Head>
  );
};

export default HelmetWrapper;
```

> Next.js Documentation: [next/head](https://nextjs.org/docs/api-reference/next/head)

### Quick Changes

* remove `canon.js` (unused, but you may want to keep it around while you develop if there is anything in there)
* rename and move `app/App.jsx` to `/pages/_app.js`
* rename and move the current Homepage component to `/pages/index.jsx`
* move `/app/components` to root `/components`
* delete `/types` folder (if exists)
* rename `/static` to `/public`

---

## Move Components

The React components and CSS currently located in the `app/` directory of a `canon-core` package need to be split into 2 separate folders:

* `pages/` - components that are attached to routes in `app/routes.jsx`. Next.js does not use a "routes" file, and relies on very specific folder/file nesting and naming conventions (see [docs here](https://nextjs.org/docs/basic-features/pages)).
* `components/` - all components that are not directly attached to a route (even if they are only used on one page), cannot be inside of the `pages/` directory. Common practices puts them all in one large nested `components/` directory, but they can really be any where _except_ `pages/`.

> Next.js Documentation: [Pages](https://nextjs.org/docs/basic-features/pages)

---

## Convert CSS

### normalize

`canon-core` comes prebuilt with a few hardcoded CSS imports, mainly `normalize.css` to reset common styles across browsers. Install it like any other dependency:

```sh
npm i normalize.css
```

And then add the global import to the top of `pages/_app.js` (along with two blueprint imports, if blueprint is used in your project):

```js
import "normalize.css";
import "@blueprintjs/core/lib/css/blueprint.css";
import "@blueprintjs/icons/lib/css/blueprint-icons.css";
```

### Components

Out of the box, Next.js supports two types of style imports:
1. global styles imported into `_app.js` (to be included for all pages)
2. scoped [CSS Modules](https://nextjs.org/docs/basic-features/built-in-css-support#adding-component-level-css) that apply CSS in JS.

The benefits of CSS Modules include:
* strict scoping of styles so that they do not interfere with other components
* chunking production build so that each page only serves styles applicable to it

Since it can be a large effort to convert current styles to CSS Modules, the quick migration is to import all of your current styles at the top of `_app.js` like this:

```js
import "$root/components/Nav.css";
import "$root/components/Footer.css";
import "$root/pages/About/index.css";
```

> Next.js Documentation: [Built-In CSS Support](https://nextjs.org/docs/basic-features/built-in-css-support)

### style.yml

Convert the current `app/style.yml` file to JavaScript using an online converter (like [this one](https://onlineyamltools.com/convert-yaml-to-json)), and copy/paste the result into a new file at root called:

`./postcss.variables.js`

You may be missing certain fallback values that we injected by canon, so if you see console warnings stating this, take a look at [this CSS file](https://github.com/Datawheel/canon/blob/master/packages/core/src/variables.css) that includes all of the canon fallbacks and add them to your new `postcss.variables.js` file.

### PostCSS

`canon-core` supports about a dozen of [postcss](https://postcss.org/) plugins to enable advanced CSS features that get transpiled down to browser code at runtime. If you have migrated your CSS to modules and are using Next.js build-in CSS, this step should not be necessary. Otherwise, create this file at root:

Install postcss plugins:
`./postcss.config.js`

And the copy/paste the following code into that file. This code injects your `postcss.variables.js` into the code, as well as enabling a custom list of postcss plugins (which all need to be installed one by one).

```js
const variables = require("./postcss.variables");
for (const key in variables) {
  if ({}.hasOwnProperty.call(variables, key) && !key.includes(" ")) {
    const fallbackRegex = /var\((\-\-[^\)]+)\)/gm;
    let match;
    const testString = variables[key];
    do {
      match = fallbackRegex.exec(testString);
      if (match) variables[key] = variables[key].replace(match[0], variables[match[1]]);
    } while (match);
  }
}

module.exports = {
  plugins: [
    "postcss-import",
    "postcss-mixins",
    [
      "postcss-preset-env",
      {
        autoprefixer: {
          flexbox: "no-2009"
        },
        stage: 3,
        features: {
          "custom-properties": true,
          "focus-within-pseudo-class": false,
          "nesting-rules": true
        }
      }
    ],
    [
      "postcss-css-variables",
      {
        preserve: true,
        variables
      }
    ],
    "postcss-flexbugs-fixes"
  ]
};
```

For this basic example, you would need to install the following dependencies:
`npm i postcss-import postcss-mixins postcss-preset-env postcss-css-variables postcss-flexbugs-fixes`

Depending on the project and it's usage of plugins, the following libraries are also included by default in `canon-core`, and may be necessary for your project:
* lost
* pixrem
* postcss-each
* postcss-for
* postcss-map
* postcss-conditionals

And finally, replace all front-end imports of `style.yml` with `$root/postcss.variables`, so something like this:
`import style from "style.yml";`

Would become this:
`import style from "$root/postcss.variables";`

> Next.js Documentation: [Customizing PostCSS Config](https://nextjs.org/docs/advanced-features/customizing-postcss-config#default-behavior)

---

## Update Routing

### Change Link Components

* replace all `import {Link} from "react-router";` imports with `import Link from "next/link";`
* replace all `to` props to `href`
* if nesting DOM elements inside of the `<Link>` component (not just simple text links), put an `<a>` tag inside of the `<Link>` and move `className` to that new `<a>` tag.

As an example, you would change the following component:

```jsx
<Link to="/about" className="link">
  <div className="link-icon">
    <SVG src="/images/icon-see-large.svg" width="50%" height="50%" />
  </div>
  <h2 className="link-title">About</h2>
</Link>
```

To this:

```jsx
<Link href="/about">
  <a className="link">
    <div className="link-icon">
      <SVG src="/images/icon-see-large.svg" width="50%" height="50%" />
    </div>
    <h2 className="link-title">About</h2>
  </a>
</Link>
```

> Next.js Documentation: [next/link](https://nextjs.org/docs/api-reference/next/link)

### Router

Don't use redux to access `router`. Remove the `connect` wrapper and use the `useRouter` hook:

```jsx
import {useRouter} from "next/router";
...
const router = useRouter();
const {pathname} = router;
```

> Next.js Documentation: [useRouter](https://nextjs.org/docs/api-reference/next/router#userouter)

---

## Fix D3plus

`d3plus-react` v1 was built for v15 of React, and as such needs some special handling to use it with the latest version of React. This requires two things:

1. using dynamic imports for any component that imports `d3plus-react` components
2. manually folding in the global config to each `config` prop

To use dynamic imports, change your component imports from this syntax:
```jsx
import WorldMap from "$root/components/Viz/WorldMap";
```

To this:
```jsx
import dynamic from "next/dynamic";
const WorldMap = dynamic(
  () => import("$root/components/Viz/WorldMap"),
  {ssr: false}
);
```

This dynamic importing will enable server-side rendering of these components. Once the visualizations are rendering, you may have a global config object in `app/d3plus.js` that you would like to apply to all visualizations. The v1 release of `d3plus-react` uses a legacy context method in React which is no longer supported in the latest versions of React. Like with the dynamic imports, until `d3plus-react` updates to suppor the latest React, we need to manually fold this global config into our visualizations. Store the file wherever you would like (maybe `helpers/d3plus.js`?), and then import it into every component that uses a `d3plus-react` visualization. 😅

```jsx
import globalConfig from "$root/helpers/d3plus.js";
import {assign} from "d3plus-common";
```

Then, use the [assign](https://github.com/d3plus/d3plus-common/#assign) function from `d3plus-common` to deeply merge your local `config` prop with the `globalConfig` like this:

```jsx
<LinePlot config={assign({}, globalConfig, {
  groupBy: "name",
  x: "date",
  y: "value"
})} />
```

If you are having issues using enter/update/exit in a custom D3 visualization, there may be a dependency mismatch between `d3-selection` and `d3-transition` (which should show as a linting error wherever you us `.transition()` in your code). If that is the case, add these 3 lines to the top of that file and use `d3Select` instead of the raw `select`:

```jsx
import {select as d3Select} from "d3-selection";
import {transition as d3Transition} from "d3-transition";
d3Select.prototype.transition = d3Transition;
```

---

## Upgrade Redux

### Dependencies

If using `redux`, you will need to manually install some new dependencies:

`npm i react-redux redux-thunk @reduxjs/toolkit`

### Store Setup

Create a new `store/index.js` directory and file that looks like this:

```js
import thunk from "redux-thunk";
import {configureStore} from "@reduxjs/toolkit";
import {setupListeners} from "@reduxjs/toolkit/query";
import {reducers} from "./reducers/index";

const middleware = [thunk];

export const store = configureStore({
  reducer: reducers,
  // Adding the api middleware enables caching, invalidation, polling,
  // and other useful features of `rtk-query`.
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(middleware)
});

// configure listeners using the provided defaults
setupListeners(store.dispatch);
```

### Connecting to the Store

Move all of your actions into `store/actions` and all of your reducers into `store/reducers`. When needing to use the store, use the new `useSelector` hook instead of the old `connect` wrapper. As an example, to grab an item from the redux state:

```jsx
import {useSelector} from "react-redux";
...
const {searchVisible} = useSelector(state => ({
  searchVisible: state.searchVisible
}));
```

And then, when you need to dispatch an action, use the new `useDispatch` hook:

```jsx
import {useDispatch, useSelector} from "react-redux";
import {searchToggle} from "$root/store/actions/search.js";
...
const dispatch = useDispatch();

const {searchVisible} = useSelector(state => ({
  searchVisible: state.searchVisible
}));

const toggleSearch => dispatch(searchToggle());
```

### Provider

As the final step, we need to manually wrap our app in the redux `<Provider>` component in `pages/_app.js`:

```js
import React from "react";
import {Provider} from "react-redux";
import {store} from "../store/index";

import "./_app.css";

import Nav from "../components/Nav";
import Footer from "../components/Footer";

const App = ({Component, pageProps}) =>
  <Provider store={store}>
    <Nav />
    <Component {...pageProps} />
    <Footer />
  </Provider>
  ;

export default App;
```

---

## Migrate Needs

Any components that use the `fetchData` function exported by `@datawheel/canon-core` must be upgraded to use the Next.js build-in `getStaticProps` function. Here is an example of a `getStaticProps` that injects a static file and the results of an async fetch function that contains an axios call:

```jsx
import {promises as fs} from "fs";
import path from "path";

import fetchLatestYear from "$root/cache/latestYear";

/** */
export async function getStaticProps() {

  const topoPath = path.join(process.cwd(), "public/topojson/world-50m.json");
  const topoFile = await fs.readFile(topoPath, "utf8");

  const latestYear = await fetchLatestYear();

  return {
    props: {
      latestYear,
      topojson: JSON.parse(topoFile)
    },
    revalidate: 60 * 60 // results will regenerate in 1 hour
  };
}
```

> Next.js Documentation: [getStaticProps](https://nextjs.org/docs/basic-features/data-fetching/get-static-props)

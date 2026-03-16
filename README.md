# Integrating Vue into Existing Application

## Expectation
In my non-Vue web application, for simplicity let's say it is a static html, I want to embed my existing vue application as a part of the web page.
```html
<html>
    <head>
        <script src="https://unpkg.com/vue@3/dist/vue.global.prod.js"></script>
    </head>
    <body>
        <div>
            ...some non-Vue content
        </div>
        <div id="vue-container"></div>
        <script type="module">

            const { createApp, ref } = Vue

            //import my vue application, let's say its name is MyLib
            import {App} from '/dist/my-lib.js'

            //classic create-and-mount
            createApp(App).mount('#vue-container');

        </script>
    </body>
</html>
```

## Problem
Web browser throws an error saying "process is not defined", which is located at the beginning of my-lib.js 
```js
const B = process.env.NODE_ENV !== "production" ? Object.freeze({})...
```


## Minimum steps to reproduce

scaffold an empty vue application, with no addiditional features or sample pages. Install and run to confirm it is working.
```bash
npm create vue@latest
npm install
npm run dev
```

add /lib/main.js (besides the existing /main.js) to export the App component
```js
import App from './App.vue'
export {App}
```

copy and merge **vite.config.js** from [Vite's documention](https://vite.dev/guide/build#library-mode).
```javascript
import { fileURLToPath, URL } from 'node:url'

import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueDevTools from 'vite-plugin-vue-devtools'
import { dirname, resolve } from 'node:path'
// https://vite.dev/config/
export default defineConfig({
  plugins: [
    vue(),
    vueDevTools(),
  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    },
  },
  build: {
    lib: {
      entry: resolve(import.meta.dirname, 'lib/main.js'),
      name: 'MyLib',
      // the proper extensions will be added
      fileName: 'my-lib',
    },
    rolldownOptions: {
      // make sure to externalize deps that shouldn't be bundled
      // into your library
      external: ['vue'],
      output: {
        // Provide global variables to use in the UMD build
        // for externalized deps
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})

```
copy and merge **package.json** from [Vite's documention](https://vite.dev/guide/build#library-mode).
```json
{
  "name": "my-lib",
  "type": "module",
  "files": ["dist"],
  "main": "./dist/my-lib.umd.cjs",
  "module": "./dist/my-lib.js",
  "exports": {
    ".": {
      "import": "./dist/my-lib.js",
      "require": "./dist/my-lib.umd.cjs"
    }
  },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.5.29"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.0.4",
    "vite": "^7.3.1",
    "vite-plugin-vue-devtools": "^8.0.6"
  },
  "engines": {
    "node": "^20.19.0 || >=22.12.0"
  }
}
```
build it with 
```bash
npm run build
```
which outputs dist/my-lib.js with no error or warning.

Then copy the dist folder to my non-Vue application, as shown in "Expection" at the beginning.

## Solution
Add the following into vite.config.js
```
define: {
    "process.env.NODE_ENV": JSON.stringify(process.env.NODE_ENV),
  },
```
so that vite.config.js looks like
```
import { fileURLToPath, URL } from 'node:url'

import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueDevTools from 'vite-plugin-vue-devtools'
import { dirname, resolve } from 'node:path'
// https://vite.dev/config/
export default defineConfig({
  define: {
    "process.env.NODE_ENV": JSON.stringify(process.env.NODE_ENV),
  },
  plugins: [
    vue(),
    vueDevTools(),
  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
      process: {env: 'production'}
    },
  },
  build: {
    lib: {
      entry: resolve(import.meta.dirname, 'lib/main.js'),
      name: 'MyLib',
      // the proper extensions will be added
      fileName: 'my-lib',
    },
    rolldownOptions: {
      // make sure to externalize deps that shouldn't be bundled
      // into your library
      external: ['vue'],
      output: {
        // Provide global variables to use in the UMD build
        // for externalized deps
        globals: {
          vue: 'Vue',
        },
      },
    },
  },
})

```

## Demo
Run a web server to access http://localhost:8000/test.html.
```bash
python -m http.server
```
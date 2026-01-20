# Bundling Guide - Interview Preparation

## Overview
Bundlers combine multiple JavaScript files and assets into optimized bundles for production. This guide covers Webpack, Vite, Rollup, and other modern bundling tools.

---

## What is Bundling?

### Problem Bundling Solves
- **Multiple HTTP requests** - Each file = separate request
- **Module compatibility** - Different module systems (ES6, CommonJS, AMD)
- **Code optimization** - Minification, tree-shaking, code splitting
- **Asset management** - CSS, images, fonts processing
- **Development experience** - Hot reload, source maps

### Before Bundling
```html
<!-- Multiple script tags -->
<script src="utils.js"></script>
<script src="api.js"></script>
<script src="components.js"></script>
<script src="app.js"></script>
```

### After Bundling
```html
<!-- Single optimized bundle -->
<script src="bundle.js"></script>
```

---

## Module Systems

### CommonJS (Node.js)
```javascript
// Export
module.exports = { add, subtract };

// Import
const { add } = require('./math');
```

### ES6 Modules
```javascript
// Export
export const add = (a, b) => a + b;
export default class Calculator { }

// Import
import Calculator, { add } from './math';
```

### AMD (Asynchronous Module Definition)
```javascript
define(['dependency'], function(dependency) {
  return {
    // module code
  };
});
```

---

## Webpack

### What is Webpack?
Most popular module bundler. Transforms dependencies into static assets.

### Core Concepts

#### 1. Entry
Starting point of dependency graph.

```javascript
module.exports = {
  entry: './src/index.js',
  // or
  entry: {
    main: './src/index.js',
    vendor: './src/vendor.js'
  }
};
```

#### 2. Output
Where to emit bundles.

```javascript
module.exports = {
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    // or for multiple entries
    filename: '[name].[contenthash].js'
  }
};
```

#### 3. Loaders
Transform non-JS files into modules.

```javascript
module.exports = {
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: 'babel-loader'
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      },
      {
        test: /\.(png|jpg)$/,
        type: 'asset/resource'
      }
    ]
  }
};
```

#### 4. Plugins
Perform wider range of tasks.

```javascript
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html'
    })
  ]
};
```

### Complete Webpack Config

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'production', // or 'development'
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.[contenthash].js',
    clean: true
  },
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-env', '@babel/preset-react']
          }
        }
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      }
    ]
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html'
    })
  ],
  optimization: {
    splitChunks: {
      chunks: 'all'
    }
  }
};
```

### Code Splitting

```javascript
// Dynamic import
const module = await import('./module.js');

// React lazy loading
const LazyComponent = React.lazy(() => import('./Component'));

// Webpack config
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all'
        }
      }
    }
  }
};
```

### Tree Shaking
Removes unused code.

```javascript
// webpack.config.js
module.exports = {
  mode: 'production', // Enables tree shaking
  optimization: {
    usedExports: true,
    sideEffects: false
  }
};

// package.json
{
  "sideEffects": false // or ["*.css"]
}
```

---

## Vite

### What is Vite?
Next-generation frontend build tool. Uses native ES modules in development.

### Why Vite?
- **Fast HMR** - Instant updates
- **Fast dev server** - No bundling in dev
- **Optimized production** - Rollup-based builds
- **Native ESM** - Uses browser's native module system

### Vite Config

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom']
        }
      }
    }
  },
  server: {
    port: 3000,
    open: true
  }
});
```

### Vite Features

```javascript
// Environment variables
import.meta.env.VITE_API_URL

// Asset imports
import logo from './logo.png?url'

// CSS modules
import styles from './App.module.css'

// JSON imports
import data from './data.json'
```

---

## Rollup

### What is Rollup?
Module bundler focused on ES modules. Great for libraries.

### Rollup Config

```javascript
// rollup.config.js
import { defineConfig } from 'rollup';
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import terser from '@rollup/plugin-terser';

export default defineConfig({
  input: 'src/index.js',
  output: {
    file: 'dist/bundle.js',
    format: 'es', // 'cjs', 'umd', 'iife'
    sourcemap: true
  },
  plugins: [
    resolve(),
    commonjs(),
    terser()
  ],
  external: ['react', 'react-dom'] // Don't bundle these
});
```

### Output Formats

```javascript
// ES Module
format: 'es'

// CommonJS
format: 'cjs'

// UMD (Universal)
format: 'umd'

// IIFE (Immediately Invoked Function Expression)
format: 'iife'
```

---

## Parcel

### What is Parcel?
Zero-configuration bundler. Works out of the box.

### Features
- **Zero config** - Works immediately
- **Fast** - Multi-core processing
- **Built-in transforms** - Babel, PostCSS, etc.
- **Hot reload** - Automatic

### Usage
```bash
# Install
npm install -D parcel

# Dev server
npx parcel src/index.html

# Build
npx parcel build src/index.html
```

---

## esbuild

### What is esbuild?
Extremely fast JavaScript bundler written in Go.

### Features
- **Very fast** - 10-100x faster than Webpack
- **Built-in** - TypeScript, JSX, minification
- **No config** - Simple API

### Usage
```javascript
// esbuild.config.js
require('esbuild').build({
  entryPoints: ['src/index.js'],
  bundle: true,
  outfile: 'dist/bundle.js',
  minify: true,
  sourcemap: true
});
```

---

## Comparison Table

| Feature | Webpack | Vite | Rollup | Parcel | esbuild |
|---------|---------|------|--------|--------|---------|
| **Config** | Complex | Simple | Medium | Zero | Minimal |
| **Speed** | Medium | Fast | Fast | Fast | Very Fast |
| **HMR** | Good | Excellent | Basic | Good | Basic |
| **Code Splitting** | Excellent | Good | Good | Good | Basic |
| **Tree Shaking** | Good | Excellent | Excellent | Good | Excellent |
| **Use Case** | Apps | Apps | Libraries | Apps | Fast builds |
| **Ecosystem** | Huge | Growing | Good | Good | Small |

---

## Common Interview Questions

### Q1: What is bundling and why do we need it?
**Answer**: Bundling combines multiple files into optimized bundles. Benefits:
- Fewer HTTP requests
- Code optimization (minification, tree-shaking)
- Module system compatibility
- Better caching strategies
- Improved performance

### Q2: What is the difference between Webpack and Vite?
**Answer**:
- **Webpack**: Bundles everything, more configurable, larger ecosystem
- **Vite**: Uses native ESM in dev (faster), bundles in production, simpler config

### Q3: What is tree shaking?
**Answer**: Dead code elimination. Removes unused exports to reduce bundle size. Requires ES modules and proper configuration.

### Q4: What is code splitting?
**Answer**: Splitting code into smaller chunks loaded on demand. Benefits:
- Smaller initial bundle
- Faster page load
- Better caching
- Parallel loading

### Q5: Explain Webpack's loaders vs plugins.
**Answer**:
- **Loaders**: Transform files (JS → ES5, CSS → modules)
- **Plugins**: Perform broader tasks (HTML generation, optimization, environment variables)

### Q6: What is Hot Module Replacement (HMR)?
**Answer**: Updates modules in runtime without full page reload. Preserves application state. Faster development experience.

### Q7: What is the difference between development and production builds?
**Answer**:
- **Development**: Source maps, no minification, fast rebuilds, HMR
- **Production**: Minified, optimized, tree-shaken, smaller bundles, no source maps

### Q8: What is a chunk?
**Answer**: A piece of code split from main bundle. Can be loaded on demand or in parallel.

### Q9: How does Webpack resolve modules?
**Answer**: Uses `resolve` configuration:
- `modules`: Directories to search
- `extensions`: File extensions to try
- `alias`: Path aliases

### Q10: What is the difference between Rollup and Webpack?
**Answer**:
- **Rollup**: Better for libraries, excellent tree-shaking, ES modules focused
- **Webpack**: Better for apps, code splitting, larger ecosystem, more features

---

## Key Concepts

### Source Maps
Maps bundled code back to source for debugging.

```javascript
// webpack.config.js
module.exports = {
  devtool: 'source-map' // or 'inline-source-map', 'eval-source-map'
};
```

### Minification
Removes whitespace, shortens variable names.

```javascript
// Before
function add(a, b) {
  return a + b;
}

// After (minified)
function add(a,b){return a+b}
```

### Asset Optimization

```javascript
// Image optimization
module.exports = {
  module: {
    rules: [
      {
        test: /\.(png|jpg)$/,
        type: 'asset',
        parser: {
          dataUrlCondition: {
            maxSize: 8192 // Inline if < 8KB
          }
        }
      }
    ]
  }
};
```

### Environment Variables

```javascript
// webpack.config.js
const webpack = require('webpack');

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.API_URL': JSON.stringify('https://api.example.com')
    })
  ]
};
```

---

## Best Practices

1. **Use production mode** - Enables optimizations
2. **Code splitting** - Split vendor and app code
3. **Tree shaking** - Remove unused code
4. **Minification** - Reduce bundle size
5. **Source maps** - For debugging (dev only)
6. **Cache busting** - Use content hashes in filenames
7. **Lazy loading** - Load code on demand
8. **Analyze bundles** - Use webpack-bundle-analyzer
9. **Optimize assets** - Compress images, use appropriate formats
10. **Keep dependencies updated** - Security and performance

---

## Bundle Analysis

### webpack-bundle-analyzer

```javascript
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin()
  ]
};
```

### Vite Bundle Analyzer

```bash
npm install -D rollup-plugin-visualizer
```

```javascript
import { visualizer } from 'rollup-plugin-visualizer';

export default defineConfig({
  plugins: [
    visualizer({ open: true })
  ]
});
```

---

## Modern Trends

### ESM-First Builds
Modern bundlers prioritize ES modules.

### Native ESM in Browsers
```html
<script type="module">
  import { add } from './math.js';
</script>
```

### Buildless Development
Tools like Vite use native ESM, no bundling in dev.

### Incremental Adoption
Gradually migrate to modern bundlers.

---

## Migration Example: Webpack to Vite

### Before (Webpack)
```javascript
// webpack.config.js
module.exports = {
  entry: './src/index.js',
  // ... complex config
};
```

### After (Vite)
```javascript
// vite.config.js
export default {
  build: {
    // Simple config
  }
};
```

---

Good luck with your interview! 🚀

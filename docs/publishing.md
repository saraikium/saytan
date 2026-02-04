# Publishing Packages

## npm

### First-time Setup

1. Create an npm account at https://www.npmjs.com/signup

2. Login from terminal:
   ```bash
   npm login
   ```

3. If using a scoped package (`@saytan/core`), create the organization first:
   - Go to https://www.npmjs.com/org/create
   - Create the `saytan` organization

### Publishing

1. Make sure you're in the package directory:
   ```bash
   cd packages/core
   ```

2. Build the package:
   ```bash
   bun run build
   ```

3. Publish (first time with public access for scoped packages):
   ```bash
   npm publish --access public
   ```

4. For subsequent publishes, just:
   ```bash
   npm publish
   ```

### Reserve the Name Quickly

To reserve the name immediately with a placeholder:

```bash
cd packages/core
npm publish --access public
```

This publishes 0.0.1. You can update it later.

---

## JSR (JavaScript Registry)

### First-time Setup

1. Create a JSR account at https://jsr.io (sign in with GitHub)

2. Create your scope:
   - Go to https://jsr.io/new
   - Create the `@saytan` scope

### Configure Package for JSR

1. Add a `jsr.json` in the package root (`packages/core/jsr.json`):
   ```json
   {
     "$schema": "https://jsr.io/schema/config-file.v1.json",
     "name": "@saytan/core",
     "version": "0.0.1",
     "exports": "./src/index.ts"
   }
   ```

2. JSR publishes from source (TypeScript), no build needed.

### Publishing to JSR

1. From the package directory:
   ```bash
   cd packages/core
   npx jsr publish
   ```

2. Or with bunx:
   ```bash
   bunx jsr publish
   ```

3. First time will open browser for authentication.

### Reserve the Name on JSR

```bash
cd packages/core
bunx jsr publish
```

---

## Publishing Both at Once

Create a script in `packages/core/package.json`:

```json
{
  "scripts": {
    "publish:npm": "bun run build && npm publish --access public",
    "publish:jsr": "bunx jsr publish",
    "publish:all": "bun run publish:npm && bun run publish:jsr"
  }
}
```

---

## Version Bumping

Before publishing new versions:

```bash
# Patch (0.0.1 -> 0.0.2)
npm version patch

# Minor (0.0.1 -> 0.1.0)
npm version minor

# Major (0.0.1 -> 1.0.0)
npm version major
```

Remember to update `jsr.json` version to match, or use a tool like `bumpp`:

```bash
bunx bumpp
```

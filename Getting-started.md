This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-nodejs-client#readme). The README is the full guide and is always the most current.

## Install

```
npm install @hotkv/client
```

Requires Node.js 18 or later.

## Quick start

```ts
import { HotKV } from "@hotkv/client";

const client = new HotKV({ url: "hotkv://127.0.0.1:6379" });

await client.set("greeting", "hello");
console.log(await client.get("greeting")); // "hello"

await client.close();
```

CommonJS works the same way:

```js
const { HotKV } = require("@hotkv/client");
```

`createClient(options)` is available as an alternative to `new HotKV(options)`
for callers who prefer a factory function.

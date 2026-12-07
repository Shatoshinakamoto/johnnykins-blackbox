# Johnnykins-Blackbox

Runtime JavaScript code obfuscation with periodic rotation for Node.js servers.

Johnnykins-Blackbox takes your server code, parses it with Babel, transforms variable names, obfuscates it with [javascript-obfuscator](https://github.com/javascript-obfuscator/javascript-obfuscator), and runs it inside a Node.js VM sandbox. It periodically re-obfuscates and re-executes the code on a configurable timer, making static analysis of a running server significantly harder.

## Features

- **Babel-based AST transformation** — renames uppercase constant variables to random identifiers
- **javascript-obfuscator integration** — applies control-flow flattening, dead code injection, string array encoding, and more
- **Periodic rotation** — re-obfuscates and re-runs your server code on a timer
- **VM sandbox isolation** — runs transformed code in a `vm.createContext` sandbox
- **Environment variable obfuscation** — remaps `.env` variable names so the original keys aren't visible at runtime
- **Dual-layer obfuscation** (`pObby`) — obfuscates the obfuscator itself on a separate rotation timer
- **Encapsulated communication** — uses a randomized global event string for signaling between the controller and the sandboxed server

## Installation

```bash
npm install johnnykins-blackbox
```

## Requirements

- Node.js >= 18.0.0

## Usage

### Basic Obfuscation (`Run`)

The `Run` class reads a server file, transforms and obfuscates it, then executes it in a VM. It re-obfuscates on the specified interval.

```js
const { Run } = require('johnnykins-blackbox');

// Arguments: serverFile, rotationInterval (ms), useEnvFile (boolean)
const obby = new Run('./server.js', 15000, true);

// To stop the rotation and terminate the VM server:
obby.break();
```

**Parameters:**
- `serverFile` — path to your server JS file (relative to `process.cwd()`)
- `rotationInterval` — how often (in ms) to re-obfuscate and restart the server code
- `useEnvFile` — set to `true` if you use a `.env` file (requires `dotenv`)

### Dual-Layer Obfuscation (`pObby`)

The `pObby` class adds a second layer: it obfuscates the `Obby.js` module itself before requiring it, on its own rotation timer.

```js
const { pObby } = require('johnnykins-blackbox');

// Arguments: serverFile, innerInterval (ms), outerInterval (ms), useEnvFile
const dual = new pObby('./server.js', 30000, 60000, true);

// For production auth servers with longer session windows:
const prod = new pObby('./server.js', 300000, 600000, true);

// To stop everything:
dual.break();
```

**Parameters:**
- `serverFile` — path to your server JS file
- `innerInterval` — rotation interval for the server code obfuscation
- `outerInterval` — rotation interval for the obfuscator module itself
- `useEnvFile` — set to `true` if you use a `.env` file

### Server Code Requirements

Your server code must include a listener on the globally-provided `GLOBALLY` object for clean shutdown between rotations:

```js
const express = require('express');
const app = express();

var listen = app.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});

// Required: listen for the rotation signal to cleanly shut down
process.stdout.on(GLOBALLY.getGlobalString(), () => {
  app.removeAllListeners();
  listen.closeAllConnections();
  listen.close();
  setTimeout(() => {}, 1000);
});

// Your routes and middleware here...
app.get('/', (req, res) => {
  res.send('Hello World');
});
```

The `GLOBALLY` object is injected into the VM sandbox automatically — it provides a randomized event name used to signal the server to shut down before re-obfuscation.

## How It Works

1. Reads your server file from disk
2. Parses the code into an AST with `@babel/parser`
3. Traverses the AST to identify and remap uppercase constant variable names to random strings
4. If using `.env`, remaps environment variable names to random keys and updates `process.env`
5. Generates the transformed code with `@babel/generator`
6. Optionally obfuscates with `javascript-obfuscator` (control flow flattening, dead code injection, string encoding, etc.)
7. Executes the result in a `vm.createContext` sandbox with access to `require`, `console`, `process` (sandboxed), `setTimeout`, etc.
8. After the configured interval, emits a shutdown signal, re-transforms, and re-runs

## Security Notes

- This tool adds obfuscation layers — it does **not** make code cryptographically secure
- Environment variable values are remapped in memory, but the `.env` file itself remains on disk
- The VM sandbox provides isolation but is not a security boundary against determined attackers
- Do not rely solely on obfuscation for protecting secrets — use proper secret management in production

## License

GPL-3.0 — see [LICENSE](./LICENSE) for details.

## Author

Johnathan Edward Brown

## Credits

- Thanks to [Vampeyer](https://github.com/vampeyer) for security design pattern discussions and guidance
- Built with [Babel](https://babeljs.io/) and [javascript-obfuscator](https://github.com/javascript-obfuscator/javascript-obfuscator)

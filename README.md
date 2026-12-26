# FrankenScriptling

A Docker image combining [FrankenPHP](https://frankenphp.dev/) with the [Scriptling](https://github.com/paularlott/scriptling) scripting language, exposed as a PHP class.

Pre-built images are available at [hub.docker.com/r/paularlott/frankenscriptling](https://hub.docker.com/r/paularlott/frankenscriptling):

```bash
docker pull paularlott/frankenscriptling:latest               # newest release, newest PHP line
docker pull paularlott/frankenscriptling:php<x.y>             # newest release for PHP <x.y>, e.g. php8.5
docker pull paularlott/frankenscriptling:<version>-php<x.y>   # a fixed release, pin this in production
```

See [Image tags](#image-tags) for what each tag means and which ones move.

## Quick Start

```bash
# Build and push all PHP versions in parallel (docker buildx bake)
make

# Build a specific PHP version
make frankenscriptling-8.6.1

# Build and push a test build from an uncommitted checkout (0.0.0-dev.<sha> tags only)
make dev-push

# Print the resolved bake configuration without building
make print

# Run tests against the default PHP version
make test
make test-php-functions   # PHP functions called from scripts, incl. exit()/fatal errors
make test-php-functions-server   # the same under concurrent load, classic and worker mode
```

## Usage

```php
<?php
$vm = new Scriptling();

// Evaluate scriptling code
$result = $vm->eval("2 + 3");          // "5"
$result = $vm->eval("[1, 2, 3]");      // "[1, 2, 3]"
$result = $vm->eval("{'name': 'Alice', 'age': 30}");  // "{'name': Alice, 'age': 30}"

// With timeout (milliseconds)
$result = $vm->evalWithTimeout(5000, "some_long_computation()");

// From a file
$result = $vm->evalFile("/app/scripts/myscript.py");
```

## Variables

```php
// Set variables
$vm->setVar("name", "Alice");
$vm->setVarInt("count", 42);
$vm->setVarFloat("pi", 3.14159);
$vm->setVarBool("active", true);
$vm->setVarNull("empty");
$vm->setVarJSON("data", '{"x": 1, "y": [2, 3]}');
$vm->setVarList("items", '[1, 2, 3]');
$vm->setVarDict("config", '{"host": "localhost", "port": 8080}');

// Get variables
$name   = $vm->getVar("name");           // "Alice" (string representation)
$name   = $vm->getVarAsString("name");   // "Alice" (as string)
$count  = $vm->getVarInt("count");       // 42
$pi     = $vm->getVarFloat("pi");        // 3.14159
$active = $vm->getVarBool("active");     // true
$data   = $vm->getVarJSON("data");       // '{"x":1,"y":[2,3]}'

// Check and manage
$exists = $vm->hasVar("name");           // true
$vars   = $vm->listVars();               // JSON array of variable names
$vm->unsetVar("name");
$vm->reset();                            // Clear all user variables, closing what scripts left open
```

Variables are available in scriptling code:

```php
$vm->setVarInt("x", 10);
$vm->setVarInt("y", 20);
echo $vm->eval("x + y");  // "30"
```

## Libraries

### Script Libraries

Register libraries written in the scriptling language:

```php
$vm->registerScriptLibrary("mymath", '
def add(a, b):
    return a + b

def multiply(a, b):
    return a * b
');
$vm->import("mymath");

echo $vm->eval("mymath.add(10, 20)");        // "30"
echo $vm->eval("mymath.multiply(5, 6)");      // "30"
```

### Import Multiple Libraries

```php
$vm->registerScriptLibrary("lib1", '...');
$vm->registerScriptLibrary("lib2", '...');
$vm->importMultiple('["lib1", "lib2"]');
```

### Register Functions

```php
$vm->registerScriptFunc("square", "lambda x: x * x");
echo $vm->eval("square(7)");  // "49"
```

## Function Calling

Call registered or defined functions directly:

```php
$vm->registerScriptFunc("add", "lambda a, b: a + b");

// Arguments passed as JSON array
$result = $vm->callFunction("add", "[10, 20]");  // "30"

// No arguments
$vm->registerScriptFunc("hello", 'lambda: "Hello!"');
$result = $vm->callFunction("hello", "");         // "Hello!"
```

## Calling PHP functions

`eval()`, `evalWithTimeout()`, `evalFile()` and `callFunction()` take an
optional last argument: an array of name => PHP callable. Each becomes a
function the script can call, for that call only:

```php
$customers = [42 => ['name' => 'Acme Pty Ltd', 'balance' => 1250.50]];

$php = [
    'get_customer' => fn(int $id) => $customers[$id] ?? null,      // closure
    'upper'        => 'strtoupper',                                // function name
    'greet'        => [new Greeter('Hello'), 'greet'],             // [object, method]
    'shout'        => 'Greeter::shout',                            // static method
];

echo $vm->eval(<<<'PY'
c = get_customer(42)
f"{upper(c['name'])} owes {c['balance'] * 1.1:.2f}"
PY, $php);                                         // 'ACME PTY LTD owes 1375.55'

echo $vm->evalWithTimeout(500, 'upper("hello")', $php);   // 'HELLO'
echo $vm->evalFile('/app/scripts/report.py', $php);

// A script function defined now and called later gets them at call time
$vm->registerScriptFunc('describe', <<<'PY'
def describe(id):
    c = get_customer(id)
    return "unknown" if c is None else upper(c["name"])
PY);
echo $vm->callFunction('describe', '[42]', $php);         // 'ACME PTY LTD'
```

Keep the array in a variable and pass it to each call that needs it.

- **Arguments and return values** convert both ways: None/null, bools, ints,
  floats and strings as themselves; lists and tuples become PHP lists; dicts
  become associative arrays in the same key order, and PHP arrays come back as
  lists (when they are lists) or dicts. Bytes become a string. Anything else
  (objects, functions, resources) is a `TypeError` in the script.
- **Keyword arguments** become PHP named arguments: `add(1, c=5)` calls
  `$add(1, c: 5)`.
- **PHP exceptions** become Scriptling exceptions the script can catch:
  `TypeError` and `ArgumentCountError` as `TypeError`, `ValueError` and
  `InvalidArgumentException` as `ValueError`, `DivisionByZeroError` as
  `ZeroDivisionError`, `OutOfRangeException` as `IndexError`, everything else
  as `RuntimeError`; `str(e)` is the PHP message. Uncaught, it ends the script
  like any script error (`hasError()`, `getLastError()`); it is not rethrown
  in PHP.
- **`exit()` or a fatal error** (memory limit, `max_execution_time`) in a PHP
  function ends the request, exactly as in plain PHP: the script stops (it
  cannot catch it), PHP code after the call does not run, and shutdown
  functions do. A fatal error exits with status 255.
- **Only during the call.** The functions are removed when the call returns
  (a variable of the same name is restored), so a later call without the
  array cannot reach them. A reference the script stored (`f = upper`), or a
  call from a background task or thread, raises `RuntimeError` instead of
  calling PHP. Nothing is kept between calls, so there is no leak in worker
  mode.
- **Not sandboxed.** A PHP function runs as ordinary PHP: the Scriptling
  security policy (filesystem, network) does not apply to what it does. Pass
  only functions the script should be able to use.
- A timeout cannot interrupt a PHP function; it stops the script once the
  function returns. Output (`echo`) from a PHP function goes to PHP's output.

## Autoload Path

Load libraries from the filesystem automatically. **The autoload path must be set before the first `eval()`/`import()`/`callFunction()` call**, because the VM is lazily initialized on first use:

```php
$vm = new Scriptling();
$vm->setAutoloadPath("/app/libs");  // MUST be set before any eval/import
$vm->import("mylib");               // loads /app/libs/mylib.py
```

The filesystem loader follows Python conventions:

- `import foo` → looks for `/app/libs/foo.py` or `/app/libs/foo/__init__.py`
- `import foo.bar` → looks for `/app/libs/foo/bar.py` or `/app/libs/foo.bar.py`

You can add multiple search paths:

```php
$vm->addAutoloadPath("/app/custom-libs");
$vm->addAutoloadPath("/app/shared-libs");
```

Directories are searched in order — first match wins.

**Important:** Call `setAutoloadPath` or `addAutoloadPath` immediately after `new Scriptling()`, before any `eval()`, `import()`, or other VM calls. The VM is created lazily on first use, so the autoload path must be configured first:

```php
// Correct
$vm = new Scriptling();
$vm->setAutoloadPath("/app/libs");
$vm->import("mylib");  // works

// Wrong
$vm = new Scriptling();
$vm->eval("1 + 1");           // VM created here, no loader set
$vm->setAutoloadPath("/app/libs"); // too late
```

## Output Capture

```php
$vm->enableOutputCapture();
$vm->eval('print("Hello from scriptling!")');
$output = $vm->getOutput();  // "Hello from scriptling!"
```

## Resource Limits

The operator sets per-VM resource limits with `SCRIPTLING_MEMORY_LIMIT` and
`SCRIPTLING_MAX_VALUE_BYTES` (bytes, unset or `0` = no limit), or with a
`[limits]` table in `SCRIPTLING_POLICY_FILE` — see
[docs/security-policy.md](docs/security-policy.md#resource-limits). PHP can
read them, and lower them for one VM, but never raise or remove them:

```php
$vm->setMemoryLimit(16 * 1024 * 1024);   // estimated memory the VM may hold
$vm->setMaxValueBytes(1024 * 1024);      // largest single string/bytes/container
$vm->eval('x = "a" * 2000000');          // fails: MemoryError
$usage = json_decode($vm->getResourceUsage(), true);  // memory_bytes, peak_memory_bytes, ...
```

A VM that goes over its memory limit has the running call cancelled with an
error containing `memory limit exceeded`; the VM stays usable afterwards.

## Error Handling

```php
$result = $vm->eval("1/0");
if ($vm->hasError()) {
    echo "Error: " . $vm->getLastError();  // "division by zero (line 1)"
}
$vm->clearError();
```

## API Reference

### Evaluation

| Method            | Parameters                                               | Return   | Description              |
| ----------------- | -------------------------------------------------------- | -------- | ------------------------ |
| `eval`            | `string $code, array $functions = []`                    | `string` | Evaluate scriptling code |
| `evalWithTimeout` | `int $timeoutMs, string $code, array $functions = []`    | `string` | Evaluate with timeout    |
| `evalFile`        | `string $path, array $functions = []`                    | `string` | Evaluate a .sling file   |

`$functions`: PHP functions the script can call during this call, see
[Calling PHP functions](#calling-php-functions).

### Variables

| Method           | Parameters                    | Return   | Description                  |
| ---------------- | ----------------------------- | -------- | ---------------------------- |
| `setVar`         | `string $name, string $value` | `void`   | Set string variable          |
| `setVarInt`      | `string $name, int $value`    | `void`   | Set integer variable         |
| `setVarFloat`    | `string $name, float $value`  | `void`   | Set float variable           |
| `setVarBool`     | `string $name, bool $value`   | `void`   | Set boolean variable         |
| `setVarNull`     | `string $name`                | `void`   | Set null variable            |
| `setVarJSON`     | `string $name, string $json`  | `void`   | Set from JSON value          |
| `setVarList`     | `string $name, string $json`  | `void`   | Set list from JSON array     |
| `setVarDict`     | `string $name, string $json`  | `void`   | Set dict from JSON object    |
| `getVar`         | `string $name`                | `string` | Get as Python's `str()`, like `eval()` |
| `getVarAsString` | `string $name`                | `string` | Get as string                |
| `getVarInt`      | `string $name`                | `int`    | Get as integer               |
| `getVarFloat`    | `string $name`                | `float`  | Get as float                 |
| `getVarBool`     | `string $name`                | `bool`   | Get as boolean               |
| `getVarJSON`     | `string $name`                | `string` | Get as JSON string           |
| `hasVar`         | `string $name`                | `bool`   | Check if variable exists     |
| `listVars`       |                               | `string` | JSON array of variable names |
| `unsetVar`       | `string $name`                | `void`   | Delete a variable            |
| `reset`          |                               | `void`   | Clear all user variables     |

### Libraries

| Method                  | Parameters                     | Return | Description                            |
| ----------------------- | ------------------------------ | ------ | -------------------------------------- |
| `registerScriptLibrary` | `string $name, string $source` | `void` | Register a script library              |
| `registerScriptFunc`    | `string $name, string $script` | `void` | Register a script function             |
| `import`                | `string $name`                 | `void` | Import a library                       |
| `importMultiple`        | `string $names`                | `void` | Import multiple libraries (JSON array) |

### Functions

| Method         | Parameters                                                 | Return   | Description                    |
| -------------- | ---------------------------------------------------------- | -------- | ------------------------------ |
| `callFunction` | `string $name, string $argsJSON, array $functions = []`    | `string` | Call a function with JSON args |

### Autoload Path

| Method            | Parameters     | Return   | Description                                     |
| ----------------- | -------------- | -------- | ----------------------------------------------- |
| `setAutoloadPath` | `string $path` | `void`   | Set directory for filesystem library loading    |
| `addAutoloadPath` | `string $path` | `void`   | Add additional directory to the autoload search |
| `getAutoloadPath` |                | `string` | Get current autoload path(s)                    |

### Output

| Method                | Parameters | Return   | Description            |
| --------------------- | ---------- | -------- | ---------------------- |
| `enableOutputCapture` |            | `void`   | Capture print() output |
| `getOutput`           |            | `string` | Get captured output    |

### Resource Limits

| Method             | Parameters   | Return   | Description                                                                  |
| ------------------ | ------------ | -------- | ---------------------------------------------------------------------------- |
| `setMemoryLimit`   | `int $bytes` | `void`   | Lower this VM's memory limit (cannot exceed the operator's limit)            |
| `getMemoryLimit`   |              | `int`    | Memory limit in force, `0` = none                                            |
| `setMaxValueBytes` | `int $bytes` | `void`   | Lower this VM's single-value limit (cannot exceed the operator's limit)      |
| `getMaxValueBytes` |              | `int`    | Value limit in force, `0` = none                                             |
| `getResourceUsage` |              | `string` | JSON: `memory_bytes`, `peak_memory_bytes`, `allocated_bytes`, `memory_limit_cancellations` |

### Error Handling

| Method         | Parameters | Return   | Description                     |
| -------------- | ---------- | -------- | ------------------------------- |
| `hasError`     |            | `bool`   | Check if last operation errored |
| `getLastError` |            | `string` | Get last error message          |
| `clearError`   |            | `void`   | Clear error state               |

### Info

| Method                 | Parameters | Return   | Description                |
| ---------------------- | ---------- | -------- | -------------------------- |
| `getScriptlingVersion` |            | `string` | Scriptling library version                                              |
| `getImageVersion`      |            | `string` | Version of this image (its tag; `0.0.0-dev` outside a release build)    |
| `getBuildInfo`         |            | `string` | JSON: `image`, `revision`, `scriptling`, `frankenphp`, `php` versions    |

## Architecture

```
PHP Request
    |
    v
FrankenPHP (PHP 8.6 + Caddy)
    |
    v
Scriptling PHP Class (FrankenPHP extension)
    |
    v
Scriptling Go VM (github.com/paularlott/scriptling)
```

Each `new Scriptling()` creates an isolated VM with its own environment. The VM is lazily initialized on first use, and all standard and extension libraries are registered automatically.

PHP functions passed to `eval()` and friends are bound into that VM for the
one call (`php_functions.go`): the extension calls them on the same PHP
thread with `zend_call_function`, converting values in both directions, and
removes them before returning.

## Build Configuration

Builds go through the Makefile, which is the one place that sets versions and
exports them to `docker-bake.hcl`; a bare `docker buildx bake` fails on
purpose. Override any variable via the environment, a local `.env` file
(gitignored), or the command line.

| Variable             | Default               | Description                                                 |
| -------------------- | --------------------- | ----------------------------------------------------------- |
| `TAG_BASE`           | `paularlott`          | Registry/namespace for image tags                           |
| `CACHE_TAG_BASE`     | empty                 | Registry for the build cache. Empty uses the local cache only |
| `FRANKENPHP_VERSION` | `1.14.3`              | FrankenPHP version                                          |
| `GO_VERSION`         | `1.27.5`              | Go toolchain the binary is built with (`GOTOOLCHAIN`)       |
| `SCRIPTLING_VERSION` | `v0.46.2`             | Scriptling version                                          |
| `PHP_VERSIONS`       | `8.6.1 8.5.14 8.4.29` | Space-separated PHP versions (built in parallel)            |
| `VERSION`            | from git              | Image version: the tag on HEAD (`v1.2.3` becomes `1.2.3`)   |

`make version` prints what a build would use. `make all` and
`make frankenscriptling-<php>` build and push a release and refuse to run
unless HEAD is a clean checkout at a version tag; `make dev` builds the
default PHP version for this machine as a local image with a `0.0.0-dev.<sha>`
version and no push.

### Image tags

The image has its own version, independent of the scriptling version inside
it: a FrankenPHP security rebuild or an extension fix is a new image version
with the same scriptling. What went into a build is recorded on the image as
labels (`org.opencontainers.image.version`, `org.opencontainers.image.revision`,
`dev.scriptling.scriptling-version`, `dev.scriptling.frankenphp-version`,
`dev.scriptling.php-version`, shown by `docker inspect`) and reported from
inside by `Scriptling::getBuildInfo()`.

`<version>` is the image version (the git tag without its `v`), `<x.y.z>` a PHP
version and `<x.y>` its PHP line; `make version` shows the ones a build uses.

| Tag                     | Moves? | Meaning                                                  |
| ----------------------- | ------ | -------------------------------------------------------- |
| `<version>-php<x.y.z>`  | no     | release `<version>` on exactly PHP `<x.y.z>`; built once |
| `<version>-php<x.y>`    | no     | the same build, named by PHP line                        |
| `php<x.y>`              | yes    | the newest release for that PHP line                     |
| `latest`                | yes    | the newest release on the newest PHP line                |

Builder images are tagged the way FrankenPHP tags its own
(`dunglas/frankenphp:<frankenphp>-builder-php<x.y>`):

| Tag                            | Moves? | Meaning                                             |
| ------------------------------ | ------ | --------------------------------------------------- |
| `<version>-builder-php<x.y.z>` | no     | the builder for `<version>-php<x.y.z>`              |
| `<version>-builder-php<x.y>`   | no     | the same build, named by PHP line                   |
| `builder-php<x.y>`             | yes    | the builder for the newest release on that PHP line |
| `builder`                      | yes    | the builder for `latest`                            |

A builder is the build stage with libphp, xcaddy and the prepared extension
source. Use one to add your own Caddy modules without copying this build:

```dockerfile
FROM paularlott/frankenscriptling:<version>-builder-php<x.y> AS builder
RUN build-frankenscriptling --with github.com/acme/caddy-module@v1.2.3 \
    && setcap cap_net_bind_service=+ep /usr/local/bin/frankenphp

FROM paularlott/frankenscriptling:<version>-php<x.y>
COPY --from=builder /usr/local/bin/frankenphp /usr/local/bin/frankenphp
```

The new binary has no capabilities of its own, so `setcap` it in the builder
stage: `COPY` keeps the capability (letting a non-root user bind ports 80/443),
whereas a `setcap` after the `COPY` stores the binary a second time in a new
layer.

`build-frankenscriptling` uses the same Caddy modules and build tags as the
published binary (Mercure, Vulcain, cbrotli, Cloudflare DNS,
transform-encoder) and appends its arguments to `xcaddy build`. Pair a builder
with the runtime tag of the same release so libphp matches.

Pin a fixed tag (or a digest, `paularlott/frankenscriptling@sha256:…`) in
production; use the floating tags to track releases. Versions bump by patch
for rebuilds and extension fixes, by minor for a scriptling upgrade or a
backwards-compatible PHP API addition, and by major if the PHP API or the
security-policy semantics change. The labels and `getBuildInfo()` (above)
say which scriptling and FrankenPHP versions an image contains. The
numbering starts at 0.33.0, matching the scriptling release it ships;
earlier `<scriptling>-php<php>` tags were retired when the scheme changed.

To release: tag the commit (`git tag v<version>`), then `make all`.

## Image and PHP extensions

The runtime image is the official FrankenPHP image rebuilt on a bare
`debian:trixie-slim`: the same PHP (`/usr/local`, plus the PHP source in
`/usr/src` for building extensions), the Scriptling-enabled `frankenphp`, and
only the Debian libraries they link against. It leaves out the compiler
toolchain the official image keeps (`$PHPIZE_DEPS`, ~350MB) and that image's
own FrankenPHP binary, so it is less than half the size (about 470MB against
1GB). Everything else matches: environment (`PHP_INI_DIR`, `PHPIZE_DEPS`, …),
entrypoint, `/app`, ports, health check.

Three differences from the official image:

- `frankenphp` already has `cap_net_bind_service`, and `/config` and `/data`
  belong to `www-data`, so `USER www-data` is all it takes to run without root
  (FrankenPHP's rootless recipe works too, but its `setcap` copies the binary
  into a new layer).
- There is no compiler in the image. `install-php-extensions` and
  `docker-php-ext-configure` / `-install` / `-enable` install the toolchain
  themselves when they need it and remove it afterwards, keeping only the
  libraries the new extensions link against — the official Alpine images do
  the same. A toolchain you installed yourself is left alone.
- `session.upload_progress.enabled` is off (CVE-2026-115560), set in
  `$PHP_INI_DIR/conf.d/zz-security.ini` so it loads after your own `php.ini`
  and ini files. Delete that file in your image if you need upload progress.

So the usual ways of adding extensions work unchanged:

```dockerfile
FROM paularlott/frankenscriptling:php<x.y>

# FrankenPHP docs: core and PECL extensions alike
RUN install-php-extensions pdo_mysql gd intl zip redis xdebug

# Official PHP image docs: core extensions
RUN apt-get update && apt-get install -y libfreetype-dev libjpeg62-turbo-dev libpng-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd
```

Keep `docker-php-ext-configure` and `docker-php-ext-install` in the same `RUN`:
in separate ones the toolchain stays in the configure layer.

A bare `pecl install` (or `phpize` on your own sources) has no such hook and
fails with `Cannot find autoconf`, as on the official Alpine images. Use
`install-php-extensions` for PECL extensions, or install the toolchain in the
same `RUN` and remove it yourself:

```dockerfile
RUN apt-get update && apt-get install -y $PHPIZE_DEPS \
    && pecl install redis && docker-php-ext-enable redis \
    && apt-get purge -y --auto-remove $PHPIZE_DEPS && rm -rf /var/lib/apt/lists/*
```

## Security Policy

Scripts only get filesystem or network access for libraries the operator
explicitly enables — everything fs/net-capable is closed by default. Set
`SCRIPTLING_ENABLED_LIBRARIES`, `SCRIPTLING_ALLOWED_PATHS`, and/or
`SCRIPTLING_NETWORK_POLICY_FILE` on the container to open specific libraries
up. They are read once and apply to the whole FrankenPHP process; a Caddy
`env` directive in a site block does not change them. See
[docs/security-policy.md](docs/security-policy.md) for the full reference,
including which libraries are gated, excluded, and the network policy file
format.

`scriptling.plugin` is separate again: `SCRIPTLING_PLUGIN`/`SCRIPTLING_PLUGIN_DIR`
let the operator pre-load specific plugin binaries, and scripts can only use
what got pre-loaded this way — `load()`/`unload()` always fail unless
`SCRIPTLING_PLUGIN_HTTP_ENABLED` opts into new HTTP(S)-only plugin loading
under the same network policy. See
[Plugins](docs/security-policy.md#plugins-scriptlingplugin) for details.

## Built-in Libraries

All Scriptling VM instances come pre-loaded with the following libraries. Use `import <name>` to access them.

### Standard Libraries

| Library     | Import Name    | Description                                                        |
| ----------- | -------------- | ------------------------------------------------------------------ |
| JSON        | `json`         | JSON encoding/decoding (`json.dumps`, `json.loads`)                |
| Regex       | `re`           | Regular expressions (`re.match`, `re.findall`, `re.sub`)           |
| Time        | `time`         | Time functions (`time.time`, `time.sleep`, `time.strftime`)        |
| Datetime    | `datetime`     | Date/time objects (`datetime.now`, `datetime.timedelta`)           |
| Math        | `math`         | Math functions (`math.sqrt`, `math.pi`, `math.sin`)                |
| Base64      | `base64`       | Base64 encoding (`base64.b64encode`, `base64.b64decode`)           |
| Hashlib     | `hashlib`      | Hashing (`hashlib.sha256`, `hashlib.md5`)                          |
| Random      | `random`       | Random numbers (`random.randint`, `random.choice`)                 |
| URL Lib     | `urllib`       | URL utilities                                                      |
| URL Parse   | `urllib.parse` | URL parsing (`urllib.parse.quote`, `urllib.parse.urlencode`)       |
| String      | `string`       | String constants (`string.ascii_letters`, `string.digits`)         |
| UUID        | `uuid`         | UUID generation (`uuid.uuid4`)                                     |
| HTML        | `html`         | HTML utilities (`html.escape`, `html.unescape`)                    |
| Statistics  | `statistics`   | Statistical functions (`statistics.mean`, `statistics.stdev`)      |
| Functools   | `functools`    | Higher-order functions (`functools.partial`, `functools.reduce`)   |
| Textwrap    | `textwrap`     | Text wrapping and indentation                                      |
| Platform    | `platform`     | Platform information                                               |
| Itertools   | `itertools`    | Iterator functions (`itertools.count`, `itertools.chain`)          |
| Collections | `collections`  | Data structures (`collections.Counter`, `collections.defaultdict`) |
| IO          | `io`           | I/O streams                                                        |
| Contextlib  | `contextlib`   | Context manager utilities                                          |
| Difflib     | `difflib`      | Diffing sequences (`difflib.unified_diff`)                         |

### Extension Libraries

| Library           | Import Name                    | Description                                                  |
| ----------------- | ------------------------------ | ------------------------------------------------------------ |
| TOML              | `toml`                         | TOML parsing/generation (`toml.loads`, `toml.dumps`)         |
| YAML              | `yaml`                         | YAML parsing/generation (`yaml.safe_load`, `yaml.safe_dump`) |
| HTML Parser       | `html.parser`                  | HTML tag parsing                                             |
| Logging           | `logging`                      | Structured logging                                           |
| Sys               | `sys`                          | Interpreter/platform info (`sys.argv`, `sys.platform`)       |
| Secrets           | `secrets`                      | Cryptographically strong random values                       |
| Shlex             | `shlex`                        | Shell-like string splitting/quoting                          |
| CSV               | `scriptling.csv`               | CSV parsing/generation                                       |
| XML               | `scriptling.xml`               | XML marshal/unmarshal                                        |
| Markdown          | `scriptling.markdown`          | Markdown to HTML rendering                                    |
| AI                | `scriptling.ai`                | AI/LLM provider integration (network-gated, see [Security Policy](#security-policy)) |
| AI Agent          | `scriptling.ai.agent`          | AI agent framework with tool calling                         |
| AI Agent Interact | `scriptling.ai.agent.interact` | Interactive agent sessions                                   |
| AI Memory         | `scriptling.ai.memory`         | Persistent memory for AI agents                              |
| MCP               | `scriptling.mcp`               | Model Context Protocol tool interaction, with `scriptling.toon` encoding (network-gated) |
| Mercure           | `scriptling.mercure`           | Publish to and subscribe at Mercure hubs (network-gated)     |
| Similarity        | `scriptling.similarity`        | Fuzzy matching and MinHash similarity search                 |
| HTML Templates    | `scriptling.template.html`     | HTML template rendering                                      |
| Text Templates    | `scriptling.template.text`     | Text template rendering                                      |

Filesystem- and network-capable libraries (`pathlib`, `os`, `fs`, `glob`,
`shutil`, `tempfile`, `tarfile`, `zipfile`, `scriptling.find`,
`scriptling.grep`, `scriptling.sed`, `requests`,
`scriptling.net.websocket`, `scriptling.net.resolve`, `subprocess`) are
**not** in this table — they're closed by default and must be enabled per the
[Security Policy](#security-policy) section above. `scriptling.plugin` is
gated the same way but by its own env vars
(`SCRIPTLING_PLUGIN`/`SCRIPTLING_PLUGIN_DIR`/`SCRIPTLING_PLUGIN_HTTP_ENABLED`),
also documented there.

### Example

```php
$vm = new Scriptling();

// JSON
echo $vm->eval('import json; json.dumps({"key": "value"})');

// Math
echo $vm->eval('import math; math.sqrt(144)');  // "12"

// TOML
echo $vm->eval('import toml; toml.loads("[db]\nhost = \\"localhost\\"")["db"]["host"]');  // "localhost"

// YAML
echo $vm->eval('import yaml; yaml.safe_load("name: test\nage: 42")["name"]');  // "test"

// Regex
echo $vm->eval('import re; re.findall(r"\\d+", "abc123def456")');  // "[123, 456]"
```

## Extensions Included

- **Scriptling** - Full Scriptling VM integration class

The binary also carries FrankenPHP's standard Caddy modules, including the
[Mercure hub](https://frankenphp.dev/docs/mercure/) (`mercure` directive and
`mercure_publish()`), built with the same `deprecated_topic`/`deprecated_claim`
tags as the official image.

Scripts can publish to and subscribe at it, or any other hub, with
`scriptling.mercure` once it is enabled with a network policy that reaches the
hub (see [Security Policy](#security-policy)).

To reach the built-in hub, start from
[`examples/mercure-local-hub`](examples/mercure-local-hub): a Caddyfile that
also serves your site's hub, and only the hub, on a loopback address of its
own (`127.0.0.2`), and a network policy that lets scripts reach that one
address. Don't allow loopback as a whole for this: the policy can't name a
port, and `allow_loopback` would also open Caddy's admin API on
`localhost:2019`.

```php
// SCRIPTLING_ENABLED_LIBRARIES=scriptling.mercure
// SCRIPTLING_NETWORK_POLICY_FILE=examples/mercure-local-hub/network-policy.toml
$vm = new Scriptling();
$vm->setVar('key', getenv('MERCURE_PUBLISHER_JWT_KEY'));
$vm->eval(<<<'PY'
import scriptling.mercure as mercure

with mercure.Client("http://127.0.0.2:8090/.well-known/mercure", key=key,
                    audience="https://example.com/.well-known/mercure") as hub:
    hub.publish("https://example.com/books/1", {"title": "Dune"})
PY);
```

`audience` is the hub's public URL, the resource identifier it checks tokens
against; what the script publishes reaches browsers subscribed on
`example.com`, since both addresses are one site and one hub.

## Notes

- The Scriptling language uses Python-like syntax (e.g., `True`/`False`, `def`, `lambda`, `import`)
- The `.` operator in scriptling is attribute access (like Python), not string concatenation
- Complex data (lists, dicts) is passed via JSON strings, or returned by a PHP function the script calls
- Each `Scriptling` instance is independent - no shared state between PHP objects
- What a script leaves open (Mercure clients and subscriptions, WebSocket connections, stdio MCP servers, zip and tar archives) is closed by `reset()`, and once the `Scriptling` object is freed and collected
- FrankenPHP is built from a patched copy so the `Scriptling` class survives config reloads (admin API `/load`, `--watch`); stock FrankenPHP only registers Go extensions on the first PHP startup ([php/frankenphp#2572](https://github.com/php/frankenphp/issues/2572)). Drop the patch in the `Dockerfile` once that is fixed upstream.

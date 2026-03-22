# okpage

Lean on modern browser standards, cloud tools, and good test and build practices to build an ok webpage. Forget about Node.js for a while.

The browser is the runtime. Protobuf is the contract. Go is the backend. Types flow from `.proto` files to editor squiggles with no compilation step in between.

---

## Principles

- **No bundler in the dev loop.** Import maps and ES modules handle dependency resolution in the browser. The code you write is the code that runs.
- **Types as communication.** `.proto` definitions are the single source of truth for data shapes. A Go CLI generates both runtime JS and `.d.ts` type declarations. VS Code typechecks your plain JS against these — red squiggles when you get a field name wrong, autocomplete when you don't.
- **Go toolchain.** Code generation, backend server, CLI utilities, and the test runner bridge are all Go. Node.js exists in the repo only as a publish target (npm/cdnjs) and for `tsc --noEmit` in CI.
- **Ship less.** One JS library file via CDN. No framework. Shadow DOM for CSS isolation. QUnit for testing. That's the dependency list.

---

## Repository structure

```
okpage/
├── jslib/          → okpage.js: lit-html + redux + side-effect middleware
├── proto/          → Go CLI: .proto → .js + .d.ts codegen
├── twirp/          → Example twirp backend, Cloud Run config, e2e tests
└── examples/
    ├── hello/      → lit-html + redux basics, minimal unit test
    ├── todo/       → frontend-only todo app, unit tested
    └── todo-twirp/ → full-stack todo app, e2e tested
```

---

## jslib — `okpage.js`

A single ES module bundling:

- **lit-html** — standalone template rendering (not LitElement). ~3.5KB gzipped.
- **redux** — state management.
- **Side-effect middleware** — replaces redux-loop with a better API. Reducers return `[state, cmd]` tuples; a middleware intercepts the command and dispatches it as a side effect. ~50 lines. No separate project.

### Build

Use esbuild (single Go binary, no Node runtime) to produce `okpage.min.js`. Publish to npm solely so CDNs pick it up. Consumers never run `npm install` — they use an import map:

```html
<script type="importmap">
{
  "imports": {
    "okpage": "https://cdn.jsdelivr.net/npm/okpage@0.1.0/dist/okpage.min.js"
  }
}
</script>

<script type="module">
  import { html, render, createStore } from "okpage"
</script>
```

lit-html source is vendored into the bundle — one file, no transitive CDN fetches.

### Shadow DOM for CSS isolation

Each component is a plain custom element with a shadow root. No base class needed.

```javascript
import { html, render } from "okpage"

class MyWidget extends HTMLElement {
  connectedCallback() {
    this.attachShadow({ mode: "open" })
    render(this.template(), this.shadowRoot)
  }
  template() {
    return html`
      <style>h1 { color: tomato }</style>
      <h1>Scoped</h1>
    `
  }
}
customElements.define("my-widget", MyWidget)
```

---

## proto — Go CLI for JS + type codegen

A Go tool (usable as a `protoc` plugin or standalone) that reads `.proto` files and generates:

1. **`.js` files** — plain ES module classes with `toJSON()` / `fromJSON()`, plus a Twirp RPC client per service using `fetch()`.
2. **`.d.ts` files** — TypeScript declaration files describing the same shapes. These are never shipped to the browser — they exist only so VS Code can typecheck your JS.

### Why not use protobuf binary in the browser?

Twirp speaks JSON over plain HTTP POST. The generated client is trivial — no binary framing, no custom transport. Skipping binary protobuf keeps the generated JS small and the Go codegen simple.

### Proto-to-type mapping

| Proto type                     | JS runtime          | `.d.ts` type          |
|--------------------------------|---------------------|-----------------------|
| `string`                       | string              | `string`              |
| `int32`, `float`, `double`     | number              | `number`              |
| `int64`, `uint64`              | string              | `string`              |
| `bool`                         | boolean             | `boolean`             |
| `bytes`                        | string (base64)     | `string`              |
| `repeated T`                   | array               | `T[]`                 |
| `map<K,V>`                     | object              | `Record<K, V>`        |
| nested message                 | nested object       | nested interface      |
| `oneof`                        | union fields        | discriminated union   |
| `google.protobuf.Timestamp`    | string (ISO 8601)   | `string`              |

### Example

Given this proto:

```protobuf
message Todo {
  string id = 1;
  string title = 2;
  bool completed = 3;
}

service TodoService {
  rpc CreateTodo(Todo) returns (Todo);
  rpc ListTodos(Empty) returns (TodoList);
}
```

The CLI generates:

**`todo.js`** — runtime code, shipped to browser:

```javascript
export function createTodo(req, opts) {
  return _call("/twirp/todo.TodoService/CreateTodo", req, opts)
}

export function listTodos(req, opts) {
  return _call("/twirp/todo.TodoService/ListTodos", req, opts)
}
```

The `_call` function uses `fetch()` by default. The remote call implementation is pluggable — pass a different function via `opts` for testing or non-HTTP transports.

**`todo.d.ts`** — type declarations, never shipped:

```typescript
export interface Todo {
  id: string
  title: string
  completed: boolean
}

export interface TodoList {
  todos: Todo[]
}

export interface CallOptions {
  baseUrl?: string
  fetcher?: (url: string, init: RequestInit) => Promise<Response>
}

export function createTodo(req: Todo, opts?: CallOptions): Promise<Todo>
export function listTodos(req: {}, opts?: CallOptions): Promise<TodoList>
```

### Scope

Support the subset of proto3 that the project actually uses. Be explicit about what is not supported (e.g., extensions, proto2 groups, streaming). Oneofs and well-known types (Timestamp, Wrappers) are worth doing. Full conformance is not a goal.

---

## Typechecking — red squiggles without TypeScript

The generated `.d.ts` files plus a `jsconfig.json` give you full editor typechecking on plain `.js` files.

### Project setup

**`jsconfig.json`** at repo root:

```json
{
  "compilerOptions": {
    "checkJs": true,
    "strict": true,
    "target": "ES2022",
    "module": "ES2022"
  },
  "include": ["src/**/*", "generated/**/*"]
}
```

That's it. No TypeScript compilation step. VS Code reads this file, enables its built-in TypeScript language service on your JS, and uses the `.d.ts` files for type information.

### What you get

```javascript
import { createTodo } from "./generated/todo.js"
import { html, render } from "okpage"

async function handleSubmit(title) {
  const todo = await createTodo({ titel: title })
  //                               ~~~~~~
  //  red squiggle: 'titel' does not exist in type 'Todo'
  //  Did you mean 'title'?

  render(html`<li>${todo.complted}</li>`, target)
  //                     ~~~~~~~~
  //  red squiggle: Property 'complted' does not exist on type 'Todo'
  //  Did you mean 'completed'?
}
```

Autocomplete shows you exactly the fields the proto defines. Hover shows the types. Go-to-definition jumps to the `.d.ts`. All without compiling anything.

### CI enforcement

```yaml
# In your GitHub Action
- run: npx tsc --noEmit --project jsconfig.json
```

`tsc` checks and exits. It never produces output files. This is the one place Node.js appears in the build pipeline. If someone ignores the red squiggles and pushes bad code, CI catches it.

### Hand-written application code

For your own (non-generated) JS, use JSDoc annotations for types:

```javascript
/**
 * @param {import("./generated/todo.js").Todo} todo
 * @returns {import("lit-html").TemplateResult}
 */
function renderTodo(todo) {
  return html`<li class=${todo.completed ? "done" : ""}>${todo.title}</li>`
}
```

JSDoc keeps the type information inline with the code. The `.d.ts` files handle the generated stuff; JSDoc handles the glue you write by hand.

---

## twirp — backend + deployment

### Structure

```
twirp/
├── cmd/server/main.go           → http.ListenAndServe with Twirp handler
├── rpc/todo/service.proto        → proto definitions (shared with JS codegen)
├── rpc/todo/service.twirp.go     → generated Go server/client
├── internal/todoserver/
│   ├── server.go                 → implements the Twirp service interface
│   └── server_test.go            → Go tests + fixture generation
├── testdata/fixtures/            → JSON request/response pairs for client-side tests
├── Dockerfile                    → multi-stage Go build → distroless
└── cloudrun.yaml                 → GCP Cloud Run service config
```

### Fixture generation from server tests

Go server tests exercise every RPC method. A test helper writes each request/response pair to `testdata/fixtures/` as JSON. These fixtures are committed (or generated in CI) and loaded by client-side QUnit tests to verify the JS client produces correct payloads and parses responses correctly — without hitting a live server.

```go
// In server_test.go
func TestCreateTodo(t *testing.T) {
    req := &pb.Todo{Title: "Buy milk"}
    resp, err := server.CreateTodo(ctx, req)
    // ... assertions ...
    writeFixture(t, "create_todo", req, resp)  // writes JSON to testdata/fixtures/
}
```

```javascript
// In QUnit test
import { createTodo } from "../generated/todo.js"
import fixtures from "./fixtures/create_todo.json" assert { type: "json" }

QUnit.test("createTodo sends correct request", async (assert) => {
  const result = await createTodo(fixtures.request, {
    fetcher: fakeFetcher(fixtures.response)
  })
  assert.deepEqual(result, fixtures.response)
})
```

### Cloud Run deployment

Twirp runs on Go's `net/http` — nothing exotic. Multi-stage Docker build produces a small image. Cloud Run serves it with automatic scaling and HTTPS.

---

## Testing — QUnit in the browser

### Philosophy

Tests are ES modules loaded via `<script type="module">`. No test bundler. QUnit and tests load async in the browser.

### Unit tests (frontend-only)

A test HTML page:

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="https://code.jquery.com/qunit/qunit-2.20.1.css">
</head>
<body>
  <div id="qunit"></div>
  <script src="https://code.jquery.com/qunit/qunit-2.20.1.js"></script>
  <script type="importmap">
  {
    "imports": {
      "okpage": "https://cdn.jsdelivr.net/npm/okpage@0.1.0/dist/okpage.min.js"
    }
  }
  </script>
  <script type="module" src="./tests/store.test.js"></script>
  <script type="module" src="./tests/todo.test.js"></script>
</body>
</html>
```

### BrowserStack + GitHub Actions (e2e)

1. Go server starts in the CI runner.
2. `browserstack/github-actions/setup-local` creates a tunnel.
3. `browserstack-runner` (the one Node CLI dev-dependency) navigates BrowserStack browsers to the QUnit test page and reports results.
4. Build fails on any QUnit assertion failure with the failure message in CI output.

```yaml
name: e2e
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build and start server
        run: |
          go build -o server ./cmd/server
          ./server &

      - uses: browserstack/github-actions/setup-env@master
        with:
          username: ${{ secrets.BROWSERSTACK_USERNAME }}
          access-key: ${{ secrets.BROWSERSTACK_ACCESS_KEY }}

      - uses: browserstack/github-actions/setup-local@master
        with:
          local-testing: start

      - name: Run QUnit tests on BrowserStack
        run: npx browserstack-runner

      - name: Typecheck
        run: npx tsc --noEmit --project jsconfig.json

      - uses: browserstack/github-actions/setup-local@master
        with:
          local-testing: stop
```

### Future: Go CLI for BrowserStack

`browserstack-runner` is a Node tool. A Go CLI that drives BrowserStack's Automate REST API + Selenium WebDriver protocol directly would eliminate the last Node runtime dependency from CI. Not a priority for v1 but a natural evolution.

---

## Style conventions

- No semicolons.
- Double quotes for strings.
- Not much code — people can convert to whatever style they want.

---

## Development

All development happens in GitHub Codespaces. The devcontainer needs: Go, `protoc`, and a browser preview port. That's the environment.

---

## What okpage is not

- Not a framework. It's a small library, a codegen tool, and a set of patterns.
- Not production-hardened (yet). It's a demonstration that modern browser standards make the React/webpack/Node stack optional for many applications.
- Not anti-TypeScript. It uses TypeScript's language service for checking. It just doesn't use TypeScript as a compilation target.

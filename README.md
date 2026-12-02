# okpage

Dec 1, 2026 · @Steve

## Overview

okpage is a way to build an OK web page. The browser is the runtime, a `.proto` file is the contract between client and server, and there is very little machinery in between.

It is a small library, a code generator and a set of patterns. It is also a statement of taste: web development is more fun when the file you save is the file the browser runs.

## Principles

Tools may check your code or generate new files, but no tool rewrites the code you wrote. A type checker is welcome because it only reads. A code generator is welcome because it writes new files. Bundlers and compilers that stand between your file and the browser are not.

The interesting parts of an app are pure functions over typed plain data. An RPC takes a request and returns a response. A state change takes the old state and a message and returns the new state. A view takes state and returns a template. Each can be tested by calling it.

Choices are judged by how fast a mistake becomes visible, to a person or to an AI. The fastest signal is a red squiggle in the editor. The next is a unit test. The last is an end-to-end run. All three should take seconds.

## Environment

okpage is meant to be worked on in the cloud, by people and by AIs alike. Nobody should have to set up a machine, and nothing should depend on a terminal on someone's laptop. Editing, checking, testing and releasing all happen in hosted environments that start in moments.

This is possible because there is so little to install. With no build chain, a workspace needs Go, protoc and the type checker, and a browser to look at the result. An environment that small is cheap to start, easy to throw away, and simple for an AI agent to drive.

Feedback is cloud-based too. Type checks, unit tests and the end-to-end run all return in seconds from wherever the work is being done, so iterating there is as quick as iterating locally.

Today the pieces are a GitHub Codespace to work in, hosted browsers for the end-to-end run, and a small container on Cloud Run to serve the result. These are the current means, not commitments.

## Contract

One `.proto` file generates both sides: the Go server interface and the JS client. A Go tool reads the file and writes plain ES modules plus `.d.ts` type declarations. Change a field name in the `.proto` and both the server and the page stop checking until they agree again.

There are two sources of truth for types. Anything that crosses the wire is defined in `.proto`. Anything that stays in the browser is defined in `.d.ts`. Wire types may be used anywhere in the page, so there is never a second client-side copy of a server type. Page types never leave the page.

Generated code runs, though you did not write it. That is acceptable because the output is plain JS that you can open and read.

```js
import { createTodo } from "./generated/todo.js"

const todo = await createTodo({ titel: "Buy milk" })
//                              ~~~~~
// 'titel' does not exist in type 'Todo'. Did you mean 'title'?
```

## Server

The server is Go with Twirp. Twirp speaks JSON over plain HTTP POST on Go's standard `net/http`, so a call can be read in the network tab and repeated with `curl`. There is no binary framing and no custom transport.

The JSON field names the server emits and the names the generated client expects must be the same convention. The code generator owns that choice so nobody else has to think about it.

## Page

Views are lit-html templates rendered into ordinary DOM. A view is a function from state to a template. Styles live in `.css` files, loaded with `<link>`, ordered with `@layer` and kept local with `@scope`. Shadow DOM is for widgets meant to be embedded in pages you do not control.

State changes go through one function, `update`. It takes the current state and a message and returns the new state plus a list of effects. An effect is a plain object that describes work to be done, such as an RPC. A single interpreter carries effects out and feeds the results back in as messages. Nothing else in the page touches the network.

URL changes arrive as messages like any other event, and going somewhere is an effect. Routing needs no library and is tested the same way as everything else.

```js
/** @returns {[State, Effect[]]} */
export function update(state, msg) {
  switch (msg.type) {
    case "add":
      return [{ ...state, saving: true }, [{ type: "rpc.createTodo", req: { title: msg.title } }]]
    case "created":
      return [{ ...state, saving: false, todos: [...state.todos, msg.todo] }, []]
    case "failed":
      return [{ ...state, saving: false, error: msg.error }, []]
    default: {
      /** @type {never} */
      const unhandled = msg
      return [state, []]
    }
  }
}

QUnit.test("add asks the server", (assert) => {
  const [state, effects] = update(init, { type: "add", title: "milk" })
  assert.true(state.saving)
  assert.deepEqual(effects, [{ type: "rpc.createTodo", req: { title: "milk" } }])
})
```

The test needs no mocks, no network and no DOM. The `never` line turns a forgotten message into a red squiggle.

## Types

Source files are plain JS. Types live in `.d.ts` files, generated or hand-written, and JSDoc comments point at them. A `jsconfig.json` with `checkJs` and `strict` turns on checking. Nothing is compiled.

The checker is `tsc`, which since TypeScript 7 is a native program with a built-in language server. It is fast enough to run on every edit, so the editor, an AI agent and CI all use the same tool and cannot disagree. CI is the backstop, not the main event.

The source is not `.ts` because browsers do not run `.ts`. If they ever do, this section changes.

## Tests

A test is a web page. It loads QUnit and the test modules with `<script type="module">`, and the browser runs them. There is no test bundler.

Most tests call `update` and compare what comes back. Some render a view into a detached node and look at the DOM. Some run the effect interpreter against fixtures, which are request and response pairs written by the Go server tests and committed to the repo, so a contract change shows up in a diff. Some replay a recorded list of messages and check the final state.

One end-to-end smoke test drives a real browser against a real server. It exists to prove the pieces are wired together, and it is quick enough for a person or an AI to run on demand.

## Dependencies

Third-party code is vendored. Each dependency is a file committed to the repo and served by your own server, with an import map giving it a name. There is no CDN and no install step for the page.

npm is used for one thing: fetching the type checker. It plays no part in what the browser loads.

## Summary

| Area | Choice | Reason |
| --- | --- | --- |
| Contract | `.proto`, generating Go and JS | One definition, checked on both sides |
| Server | Go with Twirp, JSON over POST | Readable on the wire, standard `net/http` |
| View | lit-html in ordinary DOM | Real HTML templates, no compile step |
| Styles | `.css` files with `@layer` and `@scope` | The platform already isolates styles |
| State | One `update` function, effects as data | Tested by calling it |
| Types | JS with JSDoc and `.d.ts`, checked by `tsc` | Squiggles without compiling |
| Tests | QUnit pages, committed fixtures, one smoke test | Feedback in seconds |
| Dependencies | Vendored files and an import map | Nothing fetched at run time |
| Environment | Cloud workspace, hosted browsers, small container | No local setup, for people or AIs |

## Conventions

No semicolons. Double quotes for strings. Not much code, so anyone can convert it to the style they prefer.

## Open questions

- Should `okpage.js` be a bundle, or a short readable file that sits beside vendored lit-html? The second removes the last build step, if lit-html's core module can be served as it ships.
- Should the code generator also emit the effect types, the result messages and the interpreter for each service? A lighter form is one generated map of method names to request and response types, from which the library derives the rest.
- TypeScript 7 dropped some JSDoc features on purpose. Which ones, and does okpage use any of them?

## Scope

okpage is not a framework. It is a small library, a code generator and a set of patterns.

It is not production-hardened. It shows that modern browser standards make the usual framework, bundler and Node stack optional for many applications.

It is not against TypeScript or Node. It uses TypeScript's checker on every edit. It only declines to put a tool between the file you wrote and the browser.

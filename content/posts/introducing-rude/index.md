+++
title = 'A Coding Agent in 272 Lines'
date = 2026-12-07T09:00:00-05:00
draft = false
description = 'rude is a rudimentary coding agent: a small core of named functions, two tools, and everything else is an extension it can rewrite itself.'
genre = 'project'
+++

[rude](https://github.com/amackera/rude) is a rudimentary coding
agent. The core is 272 lines of TypeScript, and it only has two
tools: `bash` and `edit`. Everything else is an extension, even some
of the parts you'd expect to be built in. Talking to Claude, for
example, is an extension, so swapping in another model provider means
replacing one file.

<video autoplay loop muted playsinline controls width="100%" aria-label="rude explaining what it is, then writing itself an extension that swaps its loading animation for a bouncing coffee cup">
  <source src="rude-demo.mp4" type="video/mp4">
</video>

## Everything is an extension

The whole program is a table of named functions. Building up context,
sending an LLM request, streaming the reply into the terminal, and
tool calls are each entries (functions) in the table. The agent loop
calls them by name. Extensions can __replace__ functions with `def`,
or __wrap__ them with `advise` (to run code before or after the
original function). That's the whole API. If you've extended Emacs
before, this will feel familiar.

Extensions are TypeScript files in `~/.rude/init.ts` or a project's
`.rude/` folder. They reload before every model request, so a change
takes effect on the next turn without a restart. Switching to a
cheaper model, for example:

```ts
export default (rude) => {
  rude.def("anthropic/options", () => ({
    model: "claude-sonnet-5-5",
    max_tokens: 64000,
    effort: "medium",
  }));
};
```

## It extends itself

Because rude knows its own API, you can ask it to change itself.
I asked it to change how it streams responses into the terminal: I
wanted them to pour down like the wall of characters from The Matrix.
From that one simple prompt, it wrote a few extensions that make it
work by wrapping two functions, `stream-delta` and `send-request`.

<video autoplay loop muted playsinline controls width="100%">
  <source src="matrix.mp4" type="video/mp4">
</video>

## Caveats

It runs whatever shell commands the model decides, with no approvals
or gates. Don't use this outside of your sandbox or you might get
hurt. It also runs a repo's `.rude/*.ts` extensions at startup, so
only run it on trusted repos. It needs Bun (and an LLM key of your
choosing).

```bash
bun add -g @amackera/rude
export ANTHROPIC_API_KEY=...
rude
```

It's small enough to read in one sitting, and that's the point.
Fork it and make it yours.

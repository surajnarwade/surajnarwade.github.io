+++
title = "Golang Context #1: What It Is and Why It Exists"
slug = "golang-context-what-is-it"
description = "A beginner-friendly intro to Go's context package: what problem it solves, the Context interface, and a runnable example you can copy and try."
author = "Suraj Narwade"
date = "2026-07-10"
category = "Blog"
tags = ["golang", "go", "context", "concurrency", "backend"]
series = ["Golang Context"]
+++

If you have written any real Go program, you have probably seen `ctx context.Context` show up as the first argument of a function and wondered what it actually does. It shows up in the standard library, in database drivers, in HTTP handlers, in gRPC, pretty much everywhere. Yet most tutorials just say "pass the context" without explaining why it exists.

This is the first post in a 3-part series where we go from zero to comfortable with context. Here is the plan:

- **Part 1 (this post):** What context is and the problem it solves
- **Part 2:** [Cancellation, timeouts, and deadlines](/blog/golang-context-cancellation-and-timeouts/)
- **Part 3:** [Context values and best practices](/blog/golang-context-values-and-best-practices/)

Let's start with the problem.

## The problem: goroutines that don't know when to stop

Go makes it very easy to start work with goroutines. But starting work is only half the story. What happens when you no longer need that work?

Imagine a web server. A user sends a request, and to answer it you fire off a database query, call two other services, and maybe kick off a background goroutine. Now the user closes the browser tab. The request is dead. But your goroutines don't know that. They keep running, holding connections, burning CPU, doing work nobody will ever read.

Here is a tiny version of the problem:

```go
package main

import (
	"fmt"
	"time"
)

func worker() {
	for {
		fmt.Println("still working...")
		time.Sleep(500 * time.Millisecond)
	}
}

func main() {
	go worker()

	// pretend this is our main work
	time.Sleep(2 * time.Second)
	fmt.Println("main is done, but worker keeps going forever")
}
```

The `worker` goroutine has no way to know that the rest of the program moved on. There is no built-in "stop" signal. You could use a channel to tell it to stop, and for one goroutine that works fine. But once you have a tree of goroutines, each starting more goroutines, wiring up stop channels by hand gets messy fast.

That is the gap context fills. It gives you a standard way to say "this work is cancelled, wind it down" and have that signal travel down through every function and goroutine involved.

## What context actually is

`context.Context` is an interface in the standard library. That is it. No magic. Here is the whole thing:

```go
type Context interface {
	Deadline() (deadline time.Time, ok bool)
	Done() <-chan struct{}
	Err() error
	Value(key any) any
}
```

Four methods. Let's read them in plain language:

- **`Done()`**: returns a channel that gets closed when the work should be cancelled. This is the "stop" signal.
- **`Err()`**: tells you why it was cancelled once `Done()` is closed (timed out? cancelled by hand?).
- **`Deadline()`**: tells you if and when this context will automatically time out.
- **`Value()`**: lets you carry request-scoped data along with the context. We cover this in Part 3.

The two you will use most are `Done()` and `Err()`. A context is basically a small object that answers one question over and over: "should I keep going, or should I stop?"

## Where every context begins

You never create a context out of thin air. You start from a root one and derive new ones from it. There are two roots:

```go
ctx := context.Background()
```

`context.Background()` is the empty starting point. It is never cancelled, has no deadline, and carries no values. Use it in `main()`, in tests, and at the top level of your program where no context has been handed to you yet.

```go
ctx := context.TODO()
```

`context.TODO()` is identical in behavior but signals intent: "I know a context belongs here, I just haven't wired it up yet." It is a placeholder you leave for your future self. Reach for `Background()` for the real root and `TODO()` when you are still figuring out the plumbing.

From either root, you derive child contexts using functions like `context.WithCancel`, `context.WithTimeout`, and `context.WithValue`. Each one wraps the parent and adds a behavior. That forms a tree, and cancelling a parent cancels all its children. We will lean on this heavily in Part 2.

## A runnable example: a worker that listens

Let's fix the earlier example. This time the worker watches `ctx.Done()` and stops cleanly when the context is cancelled. Copy this into a file and run it with `go run main.go`:

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func worker(ctx context.Context) {
	for {
		select {
		case <-ctx.Done():
			// the context was cancelled, time to stop
			fmt.Println("worker: stopping because", ctx.Err())
			return
		default:
			fmt.Println("worker: still working...")
			time.Sleep(500 * time.Millisecond)
		}
	}
}

func main() {
	// derive a cancellable context from the root
	ctx, cancel := context.WithCancel(context.Background())

	go worker(ctx)

	// let the worker run for a bit
	time.Sleep(2 * time.Second)

	// now tell it to stop
	fmt.Println("main: cancelling the worker")
	cancel()

	// give it a moment to print its goodbye before main exits
	time.Sleep(500 * time.Millisecond)
	fmt.Println("main: done")
}
```

Run it and you will see output like this:

```
worker: still working...
worker: still working...
worker: still working...
worker: still working...
main: cancelling the worker
worker: stopping because context canceled
main: done
```

The key pattern here is the `select` block. On every loop the worker checks: is `ctx.Done()` closed yet? If yes, it stops and reports `ctx.Err()`. If not, it does one more chunk of work. This is the shape of almost every context-aware loop you will write.

Notice `context.WithCancel` returns two things: the new context and a `cancel` function. Calling `cancel()` is what closes the `Done()` channel. Hold on to that idea, because Part 2 is all about the different ways to trigger cancellation.

## Where you will use context

To make this concrete, here are the everyday places context shows up:

- **HTTP servers**: every `*http.Request` carries a context via `r.Context()`, cancelled automatically when the client disconnects.
- **Database calls**: methods like `db.QueryContext(ctx, ...)` cancel the query if the context is cancelled.
- **Outgoing API calls**: `http.NewRequestWithContext(ctx, ...)` ties an outbound call to a deadline.
- **Background workers**: long-running goroutines that need a clean shutdown signal.

The common thread: any time work can outlive its usefulness, context gives you a standard handle to shut it down.

## One rule to remember

Context is meant to be passed, not stored. It travels as the first argument of a function, conventionally named `ctx`:

```go
func doSomething(ctx context.Context, arg string) error {
	// ...
}
```

Do not stuff a context inside a struct and hang on to it. Pass it down the call chain so the cancellation signal can flow with the work. We will come back to why this matters in Part 3.

That is the mental model. Context is a small object that carries a cancellation signal (and optionally a deadline and some values) down through your call tree, so that when work is no longer needed, everything involved can stop cleanly.

In the next post we get practical with the three ways to cancel: [by hand, by timeout, and by deadline](/blog/golang-context-cancellation-and-timeouts/).

Stay curious and keep coding!

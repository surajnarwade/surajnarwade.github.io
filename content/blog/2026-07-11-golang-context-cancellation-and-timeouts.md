+++
title = "Golang Context #2: Cancellation, Timeouts, and Deadlines"
slug = "golang-context-cancellation-and-timeouts"
description = "The practical half of Go's context package: WithCancel, WithTimeout, and WithDeadline explained with runnable examples you can copy and try."
author = "Suraj Narwade"
date = "2026-07-11"
category = "Blog"
tags = ["golang", "go", "context", "concurrency", "backend"]
series = ["Golang Context"]
+++

In [Part 1](/blog/golang-context-what-is-it/) we covered what context is: a small object that carries a "should I stop?" signal down through your call tree. We ended with `context.WithCancel`, where you cancel work by calling a function yourself.

But cancelling by hand is only one of three ways. This post covers all of them:

- `context.WithCancel`: cancel manually when you decide to
- `context.WithTimeout`: cancel automatically after a duration
- `context.WithDeadline`: cancel automatically at a specific time

They all do the same thing under the hood, which is close the `Done()` channel. They just differ in what triggers it. Every example here is runnable with `go run main.go`.

## WithCancel: you pull the trigger

`WithCancel` gives you a context and a `cancel` function. The context stays alive until you call `cancel()`. This is what you want when cancellation depends on some event: a user action, an error elsewhere, one goroutine finishing first.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())

	// this goroutine watches for the signal
	go func() {
		<-ctx.Done()
		fmt.Println("goroutine: received cancel signal")
	}()

	fmt.Println("main: doing some work")
	time.Sleep(1 * time.Second)

	fmt.Println("main: cancelling now")
	cancel()

	time.Sleep(500 * time.Millisecond)
}
```

The one habit to build: **always call `cancel`, even when the work finishes normally.** The idiomatic way is `defer cancel()` right after you create the context.

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
```

Why? The context holds resources internally (a goroutine and channel machinery). If you never call `cancel`, those leak. `defer cancel()` guarantees cleanup no matter how the function exits. Calling `cancel` more than once is safe, so there is no downside.

## WithTimeout: cancel after a duration

Most real cancellation is time-based. You do not want a database query or an API call hanging forever. `WithTimeout` cancels the context automatically after the duration you give it.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

// simulate work that takes 3 seconds
func slowOperation(ctx context.Context) error {
	select {
	case <-time.After(3 * time.Second):
		return nil // work finished
	case <-ctx.Done():
		return ctx.Err() // cancelled before finishing
	}
}

func main() {
	// give the operation at most 2 seconds
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	err := slowOperation(ctx)
	if err != nil {
		fmt.Println("operation failed:", err)
		return
	}
	fmt.Println("operation succeeded")
}
```

The work needs 3 seconds but the context only allows 2, so you will see:

```
operation failed: context deadline exceeded
```

`context deadline exceeded` is the error you get from `ctx.Err()` when a timeout fires. If you bump the timeout to `4*time.Second`, the operation finishes first and you get "operation succeeded". Try both.

Notice `slowOperation` uses the same `select` shape from Part 1: race the real work against `ctx.Done()`, whichever happens first wins.

## WithDeadline: cancel at a specific time

`WithDeadline` is the same idea as `WithTimeout`, except you give it an absolute time instead of a duration. In fact `WithTimeout(ctx, d)` is just shorthand for `WithDeadline(ctx, time.Now().Add(d))`.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	// cancel at a fixed point: 2 seconds from now
	deadline := time.Now().Add(2 * time.Second)
	ctx, cancel := context.WithDeadline(context.Background(), deadline)
	defer cancel()

	select {
	case <-time.After(5 * time.Second):
		fmt.Println("work finished")
	case <-ctx.Done():
		fmt.Println("stopped:", ctx.Err())
	}
}
```

Use `WithDeadline` when the cutoff is a real moment in time ("this must be done by 5pm" or "before this batch window closes"). Use `WithTimeout` when you think in terms of "no longer than X". They are interchangeable in mechanism, only the phrasing of intent differs.

## A real example: an HTTP call with a timeout

This is where context earns its keep. Here is an outbound HTTP request that gives up if the server takes too long. This is the pattern you will use constantly in real services.

```go
package main

import (
	"context"
	"fmt"
	"io"
	"net/http"
	"time"
)

func main() {
	// allow at most 2 seconds for the whole request
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()

	// this endpoint deliberately delays its response by 5 seconds
	req, err := http.NewRequestWithContext(ctx, http.MethodGet,
		"https://httpbin.org/delay/5", nil)
	if err != nil {
		fmt.Println("failed to build request:", err)
		return
	}

	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		// the timeout shows up here
		fmt.Println("request failed:", err)
		return
	}
	defer resp.Body.Close()

	body, _ := io.ReadAll(resp.Body)
	fmt.Println("got response:", len(body), "bytes")
}
```

The server waits 5 seconds but our context only allows 2, so the request aborts:

```
request failed: Get "https://httpbin.org/delay/5": context deadline exceeded
```

The important line is `http.NewRequestWithContext`. By attaching the context to the request, the HTTP client honors it. When the timeout fires, the client tears down the connection and returns immediately, instead of blocking your program for 5 seconds. No manual channel wiring, it just works because the standard library speaks context.

## How cancellation flows down the tree

Remember from Part 1 that contexts form a tree. When you derive a child from a parent, cancelling the parent cancels every child underneath it. This is what makes context scale to a whole request.

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	// parent times out after 1 second
	parent, cancelParent := context.WithTimeout(context.Background(), 1*time.Second)
	defer cancelParent()

	// child derived from parent, with a longer 5 second timeout
	child, cancelChild := context.WithTimeout(parent, 5*time.Second)
	defer cancelChild()

	select {
	case <-child.Done():
		// the child gets cancelled when the parent does, even though
		// its own timeout is 5 seconds
		fmt.Println("child cancelled after ~1s:", child.Err())
	case <-time.After(3 * time.Second):
		fmt.Println("this line never runs")
	}
}
```

Even though the child asked for 5 seconds, the parent's 1 second limit wins because cancellation flows downward. A child can be stricter than its parent, never more lenient. This is exactly what you want: a request-wide deadline that no sub-operation can escape.

## The checklist

Whenever you work with cancellation, keep these in mind:

- **Always `defer cancel()`**: even for timeouts, to release resources promptly.
- **Check `ctx.Err()` to know why**: `context.Canceled` means someone called cancel, `context.DeadlineExceeded` means a timeout or deadline fired.
- **Respect the context in loops**: use `select { case <-ctx.Done(): ... }` so long-running work can bail out.
- **Pass context down, don't ignore it**: if a function you call takes a `ctx`, give it the real one, not `context.Background()`.

That covers the mechanics of stopping work. In the [final post](/blog/golang-context-values-and-best-practices/) we look at the fourth method on the interface, `Value()`, for carrying request-scoped data, plus the best practices and pitfalls that separate clean context usage from a mess.

Stay curious and keep coding!

+++
title = "Golang Context #3: Values and Best Practices"
slug = "golang-context-values-and-best-practices"
description = "The final part of the Go context series: carrying request-scoped values with WithValue, the pitfalls to avoid, and best practices with runnable examples."
author = "Suraj Narwade"
date = "2026-07-12"
category = "Blog"
tags = ["golang", "go", "context", "concurrency", "backend"]
series = ["Golang Context"]
+++

We are at the last post of the series. So far we covered [what context is](/blog/golang-context-what-is-it/) and the three ways to [cancel work with timeouts and deadlines](/blog/golang-context-cancellation-and-timeouts/). Now we look at the fourth method on the interface, `Value()`, and then the practices that keep context clean instead of turning it into a dumping ground.

## Carrying values with WithValue

Sometimes a piece of data belongs to a whole request but does not fit neatly as a function argument. A request ID for tracing. The authenticated user. A logger already tagged with request info. This data needs to travel from your HTTP handler down through every function the request touches.

You could add it as an argument to every function, but that pollutes signatures for something incidental. `context.WithValue` lets you attach it to the context instead.

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx := context.WithValue(context.Background(), "requestID", "abc-123")

	// somewhere deep in the call stack
	id := ctx.Value("requestID")
	fmt.Println("request ID is:", id)
}
```

That works, but the string key `"requestID"` is a problem waiting to happen, and the value comes back as `any`. Let's fix both.

## Do it right: custom key types

Here is the trap. If two packages both use the string key `"user"`, one silently overwrites the other. String keys share a global namespace across your whole program.

The fix is to use an unexported custom type for your keys. Because the type is private to your package, no other package can collide with it, even if they pick the same underlying value.

```go
package main

import (
	"context"
	"fmt"
)

// unexported key type, unique to this package
type contextKey string

const userKey contextKey = "user"

type User struct {
	ID   int
	Name string
}

// helper to store a value, keeps the key private
func withUser(ctx context.Context, u User) context.Context {
	return context.WithValue(ctx, userKey, u)
}

// helper to read it back with a type assertion
func userFrom(ctx context.Context) (User, bool) {
	u, ok := ctx.Value(userKey).(User)
	return u, ok
}

func main() {
	ctx := context.Background()
	ctx = withUser(ctx, User{ID: 1, Name: "Suraj"})

	if u, ok := userFrom(ctx); ok {
		fmt.Printf("found user: %s (id %d)\n", u.Name, u.ID)
	} else {
		fmt.Println("no user in context")
	}
}
```

Output:

```
found user: Suraj (id 1)
```

Two things make this clean and safe:

- **The key type `contextKey` is unexported**, so no other package can accidentally use the same key.
- **The `withUser` and `userFrom` helpers hide the type assertion**, so callers get a typed `User` back instead of a raw `any`. This is the standard pattern the Go team recommends.

## A realistic example: middleware injecting a request ID

Where does `WithValue` actually shine? HTTP middleware. Middleware runs before your handler, attaches something to the request context, and every handler downstream can read it. Here is a full runnable server:

```go
package main

import (
	"context"
	"fmt"
	"net/http"
)

type ctxKey string

const requestIDKey ctxKey = "requestID"

// middleware attaches a request ID to the context of every request
func withRequestID(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// in real code this would be a generated UUID
		requestID := "req-42"

		ctx := context.WithValue(r.Context(), requestIDKey, requestID)

		// pass the enriched request down the chain
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

func handler(w http.ResponseWriter, r *http.Request) {
	// read whatever the middleware stored
	id, _ := r.Context().Value(requestIDKey).(string)
	fmt.Fprintf(w, "hello, your request id is %s\n", id)
}

func main() {
	mux := http.NewServeMux()
	mux.Handle("/", withRequestID(http.HandlerFunc(handler)))

	fmt.Println("listening on :8080")
	http.ListenAndServe(":8080", mux)
}
```

Run it and hit it with curl:

```bash
curl localhost:8080
# hello, your request id is req-42
```

The handler never received the request ID as an argument. The middleware put it on the context with `r.WithContext(ctx)`, and the handler pulled it back out with `r.Context().Value(...)`. This is exactly how tracing, auth, and logging middleware work in real Go services.

## What NOT to put in context values

This is the part people get wrong. `WithValue` is tempting, and it is easy to abuse. The rule from the standard library docs:

> Use context values only for request-scoped data that transits processes and APIs, not for passing optional parameters to functions.

In plain terms:

- **Good**: request ID, trace span, authenticated user, a request-scoped logger. Things tied to the lifetime of one request.
- **Bad**: configuration, database handles, service dependencies, optional function parameters. These belong in function arguments or struct fields.

If a function needs a database connection to do its job, pass the connection as an argument. Do not hide it in the context and dig it out later. Context values are invisible in function signatures, so overusing them makes code hard to follow and hard to test. Reach for a real parameter first, and only use `WithValue` when the data truly is request-scoped and would otherwise thread through many layers.

## Best practices to close the series

Here is the full checklist for using context well, pulling together all three posts:

- **Pass context as the first argument**, named `ctx`. This is the universal Go convention: `func Do(ctx context.Context, ...)`.
- **Never store a context in a struct.** Pass it through calls so cancellation flows with the work. The rare exceptions are documented types, and even those catch flak.
- **Never pass a `nil` context.** If you are unsure what to pass, use `context.TODO()`.
- **Always call `cancel`**, ideally with `defer cancel()`, even for timeouts. It releases resources right away.
- **Use custom unexported key types** for values, and wrap access in typed helper functions.
- **Keep values request-scoped.** Dependencies and config go in arguments, not context.
- **Check `ctx.Err()`** to know why work stopped: `context.Canceled` or `context.DeadlineExceeded`.
- **Respect `ctx.Done()`** in any loop or blocking operation that could run long.

## Wrapping up

Context looks intimidating when you first see `ctx context.Context` everywhere, but it comes down to a small, consistent idea: a value that flows down your call tree carrying a cancellation signal, an optional deadline, and a little request-scoped data. Once you internalize that, the whole package clicks.

If you followed along, you now know how to build a cancellable worker, apply timeouts to real HTTP calls, and pass request data cleanly through middleware. That is everything you need for day-to-day Go.

Here is the full series if you want to revisit any part:

- **Part 1:** [What context is and why it exists](/blog/golang-context-what-is-it/)
- **Part 2:** [Cancellation, timeouts, and deadlines](/blog/golang-context-cancellation-and-timeouts/)
- **Part 3:** Values and best practices (this post)

Stay curious and keep coding!

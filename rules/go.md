---
paths:
  - "**/*.go"
---

# Go coding guidelines

Use these where the project's own standards are silent.

These rules add to [Effective Go](https://go.dev/doc/effective_go), [Go Code Review Comments](https://go.dev/wiki/CodeReviewComments) and [Google's Go style guide](https://google.github.io/styleguide/go/). They don't replace them.

## 1. General style

- Prefer simple language features. Clear code beats clever code.
- Don't use one-letter or cryptic names, except for counters (`i`, `j`), receivers and values that live for a line or two.
- Pass state in. Don't manage it inside the function.
- Name methods after what they do.
- Comments explain **why**, not **what**. If the *what* is unclear, improve the names and structure.
- Give every exported name a doc comment: a full sentence that starts with the name (`// GetThing returns ...`).
- When you touch code, look for code you can remove. For example, inline a function that has only one caller.
- Use built-in types and the standard library before adding a dependency.
- Define interfaces in the package that uses them, and only when something needs one, such as a test client.
- No naked returns, except in functions a few lines long.
- Use `any`, not `interface{}`.
- Keep dates in UTC. Convert to the user's time zone only for display.

## 2. Naming

Use short forms that your team knows (`orgID`, `cfg`), but never at the cost of clarity.

| Thing | Rule | Prefer | Over |
| :-- | :-- | :-- | :-- |
| HTTP routes | short, `snake_case` | `/orgs/:orgID/...`, `/org_emails/...` | `/organizations/:id/...`, `/orgemails/...` |
| Route params | explicit | `:orgID` | `:id` |
| Query params | `snake_case` | `?org_id=` | `?organization_id=` |
| Function params | explicit | `func(orgID string)` | `func(id string)` |
| Types / struct fields | short | `OrgID` | `OrganizationID` |
| JSON tags | `snake_case` | `json:"org_id"` | `json:"organization_id"` |
| Context keys | `snake_case` | `"org_id"` | `"organization_id"` |
| Log fields | `snake_case` | `"org_id": orgID` | `"organization_id": orgID` |
| Directories / files | `snake_case` | `org_emails/`, `org_emails.go` | `organization_emails.go` |
| Packages | lower case, one word | `orgfeatures` | `org_features`, `orgFeatures` |

If a package name is hard to make one word, ask whether it needs its own package at all.

- Keep initialisms in one case: `URL`, `ID`, `HTTP`, never `Url` or `Id`.
- Don't repeat the package name: `orgs.Service`, not `orgs.OrgService`.
- Don't put the type in the name: `users`, not `userSlice` or `userMap`.
- Match name length to scope: the further a value travels, the longer its name.
- Receiver names are one or two letters, the same on every method of a type (`h *Handler`, `c *Client`).

## 3. Error handling

### Internal code

- Wrap errors with context using `fmt.Errorf("doing x: %w", err)`. Check them with `errors.Is` and `errors.As`, not by comparing strings.
- Add context where it helps the reader of the final message. Don't wrap at every level just to wrap.
- Error strings start in lower case and don't end with punctuation, because they get joined into longer messages.
- Handle an error once: log it or return it, not both. The caller that handles the error logs it.
- Return early. Keep the normal path at the left margin, and don't use `else` after a `return`.
- Don't `panic` for ordinary errors. Return an error.

```go
func parse(rawURL string) (*url.URL, error) {
	u, err := url.Parse(rawURL)
	if err != nil {
		return nil, fmt.Errorf("parsing url %q: %w", rawURL, err)
	}
	return u, nil
}
```

### Errors from other services

- Never pass another service's error or data straight back to an external user.
- The client for that service returns its error unchanged.
- The handler logs it, maps the errors it knows to responses, and returns a 500 for anything else.

```go
thing, err := h.things.GetThing(ctx, thingID)
if err != nil {
	switch {
	case errors.Is(err, things.ErrForbidden):
		http.Error(w, "forbidden", http.StatusForbidden)
	case errors.Is(err, things.ErrNotFound):
		http.Error(w, "not found", http.StatusNotFound)
	default:
		logger.ErrorContext(ctx, "getting thing", "thing_id", thingID, "error", err)
		http.Error(w, "internal error", http.StatusInternalServerError)
	}
	return
}
```

## 4. Imports

- Two groups, split by a blank line: standard library, then everything else. `goimports` does this for you.
- Rename an import only to avoid a name clash. When names clash, rename the more local import.
- Don't alias packages whose name already differs from the path (`go-nsq` is already `nsq`), or versioned paths (`elastic/v7` is already `elastic`).
- Don't put test clients in their own sub-package, which forces aliases. Keep them in the same package as the real client (`db.TestClient`, not `db/testclient`).
- No dot imports (`import . "pkg"`).
- Blank imports (`import _ "pkg"`) go only in `main` packages and tests.

```go
import (
	"fmt"
	"net/http"

	"github.com/julienschmidt/httprouter"
	"github.com/nsqio/go-nsq"
)
```

## 5. Google's Go style

A summary of Google's guide. The rules above win where they differ. For a case this file doesn't cover, read the full copies in `~/src/github.com/zainkai/dotclaude/references/google-go/`: `guide.md` (principles), `decisions.md` (rules) and `best-practices.md` (advice). Search them by heading; don't read them whole.

Readable code is, in order of importance: clear, simple, concise, maintainable, consistent.

- **Make a key detail hard to miss.** Comment a line that turns on one character (`=` against `:=`, a `!`, `err == nil`).
- **Package names** are short, lower case, and say what the package does. Avoid `util`, `common` and `helpers`.
- **Constants** use MixedCaps like any other name (`MaxLength`, not `MAX_LENGTH`).
- **Package comment:** write it once, in one file.
- **Named results** only when they explain something the types don't, such as two return values of the same type.
- **Errors:** return `error` as the last result. Put `%w` at the end of the message. Don't signal failure with a special value like `-1` or `""`; return an `error` or an `ok` bool.
- **Panic** only for bugs that can't happen. `Must` functions only at program start or in tests.
- **Context** is always the first parameter. Don't store it in a struct.
- **Goroutines:** make it clear when each one exits. Prefer functions that finish their work before they return; let the caller add concurrency.
- **Interfaces:** keep them small. Return concrete types.
- **Pass values.** Don't pass a pointer just to save bytes (`*string`, `*io.Reader`). Large structs are the exception.
- **Nil slices:** prefer `var s []T`. Check emptiness with `len(s) == 0`, not `s == nil`.
- **Formatting:** use `%q` for strings in messages. Name the fields in struct literals of types from other packages.
- **Globals:** avoid package-level mutable state. Pass dependencies in.

### Tests

- Write failure messages as `Func(input) = got, want want`. Print the input, and `got` before `want`.
- Use `cmp.Diff` for structs and slices, and say which side is which in the message.
- Don't build assertion helpers. Write plain `if` checks with `t.Errorf`.
- Keep going after a failure (`t.Error`). Use `t.Fatal` only when setup fails and the rest of the test can't run. Never call `t.Fatal` from a goroutine you started.
- Use table-driven tests when the cases share logic, with subtests named after each case.
- Test what callers branch on (`errors.Is`), not the error's text.

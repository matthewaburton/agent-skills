# Go comments

Go conventions for [SKILL.md](../SKILL.md).

## Openings

| Declaration | Opening |
|---|---|
| Package | `Package garden ...` |
| Function | `Level returns ...`, `Water waters ...` |
| Function returning a bool | `IsOpen reports whether ...` |
| Error variable | `ErrDry means ...` |
| Type | `A Bed is ...` |
| Type satisfying an interface | `Solenoid implements garden.Valve ...` |

The contract of an interface method belongs on the interface. The implementation says what is particular to it.

## What to state

- **Package:** what the name cannot say, such as what it leaves to callers.
- **Struct field:** its unit or format, and what zero or nil means, unless the type shows it.
- **Constant or option:** why this value, or why not the default.
- **Errors:** which ones callers can match with `errors.Is` or `errors.As`, and what has already happened when one is returned.
- **Context:** what is left undone, or still running, when it ends early.
- **Concurrency:** readers assume that a type is not safe for concurrent use, and that a top-level function is. State any exception.
- **Files split by build tag:** a complete contract in each, because `go doc` shows one platform at a time.

Name a test for the behavior, as a sentence: `TestWaterClosesTheValveWhenCanceled`.

## Example

```go
// Water waters bed for d, then closes the valve. It returns ErrDry, having opened
// nothing, when the tank can't cover the whole run. If ctx ends during the run, the
// valve closes early and the error wraps ctx's. A failed close is an error too, even
// after a complete run.
func (c *Controller) Water(ctx context.Context, bed Bed, d time.Duration) (err error) {
	// Check the tank before opening anything, so that a run it can't cover never
	// starts.
	level, err := c.tank.Level(ctx)
	if err != nil {
		return fmt.Errorf("read the tank: %w", err)
	}
	if level < bed.Flow*d.Minutes() {
		return ErrDry
	}

	// Arrange the close before the open, since an open that reports an error may
	// still have let water through. The close outlives ctx: a canceled run must not
	// leave the valve open.
	defer func() {
		err = errors.Join(err, c.valve.Close(context.WithoutCancel(ctx), bed.ID))
	}()
	if err := c.valve.Open(ctx, bed.ID); err != nil {
		return fmt.Errorf("open the valve: %w", err)
	}

	// Let the water run until the time is up or ctx ends.
	select {
	case <-time.After(d):
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

## Checks

Before committing a comment pass, print the changed lines that are not plain comments:

```
git diff HEAD --no-color --no-ext-diff -U0 -- ':/*.go' |
  awk '/^diff /{h=1} /^@@/{h=0; next} !h && /^[-+]/ && !/^[-+][ \t]*(\/\/([ \t].*)?)?$/'
```

Trailing comments and gofmt alignment are fine. A `//go:` or `//nolint` line is not. Check by eye for what it misses: `// Output:` lines, `//` inside raw strings, and untracked files.

golangci-lint can check form (`godot`, `revive`, `godoclint`, `misspell`). No linter checks truth.

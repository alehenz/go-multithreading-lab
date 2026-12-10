# Go Multithreading Lab: Banking Example

A small Go project that uses a bank account to show how concurrency goes wrong and how to fix it. The same scenario (a customer with a $1000 balance making withdrawals) is implemented four ways.

## Parts

| Folder | Approach | What happens |
|---|---|---|
| `part3_sequential` | Sequential baseline | Withdraws $700, then $500. The second is declined. Final balance: $300. |
| `part4_race` | Race condition | Two goroutines withdraw $700 and $500 with no synchronization. Both pass the balance check before either subtracts, so the balance ends at -$200. |
| `part5_channel` | Channels | Transactions are sent to a single processor goroutine through a channel, so only one goroutine ever touches the balance. Also tracks a bank ledger and handles deposits. |
| `part6_mutex` | Mutex + WaitGroup | Two withdrawals and a deposit run concurrently, with `sync.Mutex` protecting the balance and `sync.WaitGroup` waiting for completion. |

## Running

Each part is its own Go module, so run them from inside each folder:

```bash
cd part3_sequential && go run .
cd ../part4_race && go run .
cd ../part5_channel && go run .
cd ../part6_mutex && go run .
```

To see the race detector flag Part 4:

```bash
cd part4_race && go run -race .
```

Requires Go 1.25 or later.

## Key takeaways

- **Check-then-act is not atomic.** In Part 4, the balance check and the subtraction are separate steps, so two goroutines can both pass the check. A short sleep between them makes the bug show up every time.
- **Channels avoid sharing.** In Part 5, one goroutine owns the balance, so no lock is needed. This follows Go's "share memory by communicating" idea.
- **A mutex makes access safe, not deterministic.** In Part 6 the balance is never corrupted, but the final result depends on which goroutine runs first (it can end at $1300, $1800, or $2000). Safe and predictable are different guarantees.
- **Wait for your goroutines.** Use `sync.WaitGroup` or a done channel rather than `time.Sleep`.

## Screenshots

Sample runs are in the `Screenshot/` folder.

# Call the Bitcoin number

One short call: a definite Bitcoin price for a named moment, plus one
sentence saying why price sits there.

**The call: Bitcoin (BTC/USD) at 2026-12-06T13:45:00Z will be $42,150.**

> Bitcoin keeps sliding toward $42,150 because the forced deleveraging cascade
> that cut it from $59,000 to $43,000 in three days is still unwinding, with
> long liquidations feeding fresh selling faster than dip buyers are stepping
> in.

## Run it

```sh
node main.ts
```

Node 22+, no dependencies. The program prints the call — the price number
plus the one reasoning sentence — as clean stdout and exits 0.

## Files

- `main.ts` — the entry; its output is the call.
- `DESIGN.md` — the reasoning behind the number (grounding, driver, size of
  move, what would prove it wrong).
- `package.json` — minimal Node 22 package.
- `LICENSE` — MIT.

## Competition

make.fun bounty `u-clever-harbor-75-call-the-bitcoin-number-858dd2c2`.
Entries close 2026-12-06T13:45:00Z. Prize $2, top 8 paid. No entry fee.

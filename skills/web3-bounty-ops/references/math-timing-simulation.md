# Screening math/timing candidates by simulation (cheap, decisive)

When a candidate is 'this formula lets someone extract value', stop reading and simulate it in Python first. Ten minutes of arithmetic kills or confirms more candidates than an hour of code review, and the result is quotable in the report.

## Procedure
1. Transcribe the on-chain formula exactly (integer semantics: floor vs ceil, which divisor, which order of operations). Keep integers, not floats, when the contract uses integers.
2. Identify the manipulation knob: time between calls, call frequency, split vs single call, ordering of two operations.
3. Compute the attacker's objective function under both extremes and compare (e.g. one big call vs N small calls summing to the same total).
4. If the attacker's share of gain is zero or negative in both extremes and the function is monotone in between, the candidate is dead — write the one-line proof into the notes.
5. If gain is positive, bound it: per-call bound × max calls per unit time × period, minus the attacker's cost (fees, price impact, capital lock). Positive-bounded-only-after-a-year or cost ≥ benefit = not reportable.

## Worked shape (accrual minting)
`mint(t) = S · Δapr · t / (C + y·t)` — the interesting question is whether frequent triggering mints MORE than one accrual over the same span. Because `f(t) = t/(C + y·t)` is concave (f'>0, f''<0), `Σ f(tᵢ) ≤ f(Σ tᵢ)`: splitting is strictly worse for the attacker. Combined with 'the mint goes to protocol vaults, not to the caller', the timing lane is dead twice over — that single sentence closes it.

Second-order rule: before claiming a timing/extraction bug, name the party who RECEIVES the value. If tokens accrue to protocol reserves and the caller merely triggers the accrual, any 'front-run the accrual' story needs a separate path to convert reserve value into attacker value, or it is not a finding.

## Rounding candidates
The quick screen: compute the worst-case rounding error per operation, multiply by the number of operations an attacker can make in the cheapest unit (1 wei/atom trade, repeated), and compare with the cost of those operations. Sub-unit drift with gas/fee cost above it = Info, not Low. Consistent pro-protocol rounding (floor on user output, ceil on fee) is deliberate and out of scope.

# Tamarin Cheat Sheet

## Rules

Complete reference: [link](https://tamarin-prover.github.io/manual/master/book/005_protocol-specification-rules.html)

```tamarin
rule RuleName:
  let t3 = t2 in  // optional
  [ F1(t1, t2) ]  // premise (multiset/list of facts)
  --[ L(t1) ]->
  [ F2(t3) ]      // conclusion (multiset/list of facts)
```

- `F1`, `F2` are *facts*
- `L` is an *action fact*
- `t1`, `t2`, `t3` are *terms*

## Reserved Facts

- `Out(m)` - Send `m` (only in conclusion)
- `In(m)` - Receive `m` (only in premise)
- `Fr(x)` - Generate unguessable/fresh value `x` (only in premise)

## Terms

Complete reference: [link](https://tamarin-prover.github.io/manual/master/book/004_cryptographic-messages.html)

- Messages (anything), e.g., `m`
- Constants, e.g., `'constant'`
- Unguessable (fresh) values, e.g., `~k`
- Public values, e.g, `$P`
- Function application `f(t1, t2)`

## Functions + Equations

### Custom

Define function `senc` with 2 arguments and `sdec` with 2 arguments:

```tamarin
functions: senc/2, sdec/2
```

Define equation for aforementioned functions:

```tamarin
equations: sdec(senc(m, k), k) = m
```

### Built-Ins

Import [built-in theory](https://tamarin-prover.github.io/manual/master/book/004_cryptographic-messages.html#sec:builtin-theories) `symmetric-encryption` (which "imports" custom definition from above):

```tamarin
builtins: symmetric-encryption
```

## Lemma + Restrictions

Complete reference: [link](https://tamarin-prover.github.io/manual/master/book/007_property-specification.html)

### Formulas

- `All v. p`: For all `v`, `p` holds
- `Ex v. p`: For some `v`, `p` holds
- `L(t1, ...) @ #x`: Action fact `L` occurs at timepoint `#x` with arguments `t1, ...`
  - You can use the reserved action fact `K(x)` to express that the adversary knows term `x`.
  - Sometimes, you may also need to use `KU(x)` in auxiliary lemmas. `KU` means that the adversary used term `x` to construct a message.
- `#i < #j`: Timepoint `#i` is smaller than timepoint `#j`
- `t1 = t2` / `#i = #j`: Terms (or timepoints) are equal
- Standard logical operands: `p & q`, `p | q`, `not p`,`p ==> q` (equivalent to `p | not q`)

### Lemmas

Properties you want to be true of your model.

```tamarin
// Usually: verify that something you expect to be impossible is impossible
lemma ForAll:
  all-traces
  "All m #x. Secret(m) @ #x ==> not Ex #y. K(m) @ #y"

// Usually: verify that something you expect to be possible is possible
lemma ForSome:
  exists-trace
  "Ex #t. ProtocolCompleted() @ #t"
```

### Restrictions

Assumptions of your model.
Often used to implement "helpers".

```tamarin
restriction Eq:
  "All t1 t2 #x. Eq(t1, t2) @ #x ==> t1 = t2"
```

## Authentication Patterns

### Tracking Authentication State

Use persistent facts (with `!`) to track long-term keys:

```tamarin
[ !LongTermKey($A, ~k) ]
```

Use regular facts to track protocol state:

```tamarin
[ St_Authenticated($A, $B) ]
```

### Authentication Action Facts

Document authentication events:

```tamarin
--[ Authenticated($A, $B) ]->
```

### Authentication Lemmas

Prove that authentication occurred:

```tamarin
lemma Authentication:
  "All A B #t. Authenticated(A, B) @ #t ==> Ex #s. InitAuth(A, B) @ #s & #s < #t"
```


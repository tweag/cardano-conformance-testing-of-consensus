# Exposable Tests

## Problem

Our original plan was to expose the existing Genesis and PeerSimulator test
suites from `ouroboros-consensus` to other node implementations as-is.

In practice, that isn't possible. A large part of the suite tests
`cardano-node` implementation details rather than protocol-level behaviour:
which exception a mini-protocol client throws, which internal events are
traced, how the node tears down its own threads. These properties read state
that only exists inside `cardano-node`, and another implementation can
conform to the protocol without matching them.

We therefore narrow what we deliver: only the tests whose properties are
stated over the node's externally observable behaviour, which can be exposed
without change. The rest remain in-process `cardano-node` tests.

## Goal

Ship a conformance test suite that matches the proposal: tests that any node
implementation can run, whose properties depend only on what the `runner` can
observe from outside the node.

To be confident about which tests qualify, we encode the distinction in the
types. `StateView` is split into its observable part and its
`cardano-node`-internal part. A test that can be exposed must work without
the internal part. This is a sanity check, not a goal in itself: it tells us
which tests we can expose, and keeps tests that read internals out of the
exposed suite as the code changes.

## Design

### `StateView`

Split `StateView` into the part observable over the network and the part only
available in-process. The latter becomes a type parameter.

```haskell
-- Test.Consensus.PeerSimulator.StateView

data StateView blk t = StateView
  { svSelectedChain :: AnchoredFragment (Header blk)
  , svTipBlock      :: Maybe blk
  , svInternals     :: t
  }

-- | Observations only available when running the NUT in-process.
data Internals blk = Internals
  { svPeerSimulatorResults :: [PeerSimulatorResult blk]
  , svTrace                :: [TraceEvent blk]
  }

-- | The view of an in-process run.
type FullStateView blk = StateView blk (Internals blk)
```

`svSelectedChain` and `svTipBlock` are what the `runner` reconstructs from the
NUT's tip.

Helpers that read internals (`exceptionsByComponent`,
`collectDisconnectedPeers`, the `Condense` instance's results section) take
`FullStateView blk`. Helpers that only read observable fields
(`honestImmutableTip`, `selectedHonestChain`, ...) are generalized to
`StateView blk t`.

The `runner`'s simulated peers could also observe which peers the NUT
disconnects, but no shipped test needs that, so it is left out until one
does.

### `ConformanceTest` and `TestSuite`

Thread `t` through:

```haskell
data ConformanceTest blk t = ConformanceTest
  { ctGenerator       :: Gen (GenesisTestFull blk)
  , ctSchedulerConfig :: SchedulerConfig
  , ctShrinker        :: GenesisTestFull blk -> StateView blk t -> [GenesisTestFull blk]
  , ctProperty        :: GenesisTestFull blk -> StateView blk t -> Property
  , ...
  }

data TestSuiteData blk t
data TestSuite blk t key
```

`mkTestSuite`, `newTestSuite`, `at`, `getTest`, `group`, etc. gain the `t`
parameter and are otherwise unchanged.

### Exposable versus in-process tests

- An **exposable test** is polymorphic in `t`:
  `forall t. ConformanceTest blk t`. Parametricity guarantees it cannot inspect
  `svInternals`.
- An **in-process test** is `ConformanceTest blk (Internals blk)`.

The in-process `tasty` suite instantiates everything at `t ~ Internals blk`:
exposable tests specialize to it without change. The exposed suite is
instantiated at `t ~ ()`, and can only contain exposable tests; putting an
in-process test there is a type error.

```haskell
-- In-process: all tests, used by tasty.
testSuite        :: TestSuite blk (Internals blk) TestKey

-- Exposed: used by testgen and the runner.
exposedTestSuite :: TestSuite blk () ExposedTestKey
```

Exposable test modules export their suites polymorphically, so both
`testSuite` and `exposedTestSuite` can include them:

```haskell
-- Rollback.hs
testSuite :: ... => TestSuite blk t TestKey
```

### Running

- The in-process runner (`runGenesisTest`, `snapshotStateView`) produces a
  `FullStateView blk`, as it does today.
- The `runner` builds a `StateView blk ()` from the NUT's tip, and only looks
  up keys in `exposedTestSuite`.
- `RunGenesisTestResult` and `Classifiers.resultClassifiers` stay at
  `FullStateView`; they belong to the in-process runner.

### Security Parameter

The exposable tests' generators pick `k` (`gtSecurityParam`) per test case,
and their properties depend on it: for example, `Rollback.CanRollback`
expects a rollback of at most `k` blocks to succeed and `CannotRollback`
expects one of more than `k` to be refused. The NUT reads `k` from its
genesis configuration, so the two must agree.

Rather than making `k` configurable per test case, the exposed suite fixes
a single, statically-known `k`:

- The exposed generators produce test cases with this `k` only. It should be
  small, so that test cases stay small and fast; mainnet's `k = 2160` is not
  usable.
- We ship NUT configuration files (genesis files and node configuration) with
  the same `k`. The `runner` documentation tells implementers to start the NUT
  with them.
- `testgen` records `k` in its output, and the `runner` refuses to run a test
  case whose `k` differs from the expected one, rather than reporting a
  spurious failure.

Other parameters baked into the shipped configuration (e.g. Praos rather than
Genesis mode) are treated the same way.

## Classification of Existing Modules

Determined by whether the module's properties or shrinkers read
`svPeerSimulatorResults` or `svTrace` (directly or via
`exceptionsByComponent`).

| Module | Kind | Notes |
|---|---|---|
| `PeerSimulator.Tests.Rollback` | Exposable | Reads only `svSelectedChain` |
| `Genesis.Tests.LongRangeAttack` | Exposable, not shipped | Reads only the selected chain, but its property is wrong for conformance (see below) |
| `PeerSimulator.Tests.Timeouts` | In-process | `exceptionsByComponent` |
| `PeerSimulator.Tests.LinkedThreads` | In-process | `exceptionsByComponent` |
| `Genesis.Tests.LoP` | In-process | `exceptionsByComponent` |
| `Genesis.Tests.LoE` | In-process | `exceptionsByComponent` |
| `Genesis.Tests.DensityDisconnect` | In-process | `exceptionsByComponent` |
| `Genesis.Tests.Uniform` | In-process | `collectDisconnectedPeers`; also tests Genesis |
| `Genesis.Tests.CSJ` | In-process | `svTrace` |

Shrinkers in `PointSchedule.Shrinking` take a `StateView` but do not read it;
generalize them to `StateView blk t`.

### What We Can Ship

Of the **26** test classes in the suite, we can ship **2**:

- `Rollback.CanRollback`
- `Rollback.CannotRollback`

| Module | Test classes | Shipped |
|---|---|---|
| `Rollback` | 2 | 2 |
| `LongRangeAttack` | 1 | 0 (property assumes Praos is attacked) |
| `Uniform` | 6 | 0 (requires Genesis) |
| `LoP` | 7 | 0 |
| `CSJ` | 4 | 0 |
| `LoE` | 2 | 0 |
| `Timeouts` | 2 | 0 |
| `DensityDisconnect` | 1 | 0 |
| `LinkedThreads` | 1 | 0 |
| **Total** | **26** | **2** |

The 6 `Uniform` classes test Genesis, which not every implementation
supports, and check which peers were disconnected. They are not shipped. The other 17
classes test `cardano-node` implementation details, and stay in-process
only.

`LongRangeAttack.WithOneAdversary` only reads observable state, but its
property is negated: it asserts that the node *selects the adversary's
chain*, which is the expected failure of Praos without Genesis. A node
passes by falling for the attack, and a better-behaved node fails. It also
depends on the adversary's chain reaching the node first, which is a timing
assumption. It is not a meaningful conformance test.

The two `Rollback` classes are hand-crafted, tiny schedules with no
shrinker. They exercise neither the generators nor the shrinking machinery
in a meaningful way.

### New Praos Chain Selection Tests

To deliver meaningful conformance coverage, we write new tests of Praos chain
selection, as part of this work. They:

- read only `svSelectedChain`, so they are exposable;
- use the existing generators (`genChains`, point schedules) with the
  shipped `k`;
- shrink with `PointSchedule.Shrinking.shrinkPeerSchedules`;
- avoid depending on the relative arrival order of blocks from different
  peers, unless the schedule makes that order unambiguous.

Candidate properties, each to be its own test class:

- Among peers serving forks within `k` of the tip, the node selects the
  longest.
- The node switches to a longer fork that only becomes available later.
- The node does not switch away from its selection to a fork of equal
  length.
- The node does not select a fork that diverges more than `k` blocks back,
  however long it is.

The exact set is decided during implementation.

## Work Breakdown

Tasks are ordered by dependency, and start from the upstream state of
`ouroboros-consensus` and `cardano-node`. Tasks within the same step can
proceed in parallel. Each task should build cleanly with
`nix develop --command cabal build ...` in its repository.

### Step 1: Core types (`ouroboros-consensus`)

1. **`StateView`.** In `PeerSimulator/StateView.hs`, introduce
   `StateView blk t`, `Internals blk` and `FullStateView`. Retype
   `exceptionsByComponent`, `collectDisconnectedPeers` and the `Condense`
   instance against `FullStateView`.
2. **`ConformanceTest` / `TestSuite`.** In `Genesis/Setup.hs` and
   `Genesis/TestSuite.hs`, add the `t` parameter. Generalize
   `honestImmutableTip` and `selectedHonestChain` to `StateView blk t`.
   `runConformanceTest` / `toTestTree` operate at `Internals blk`.
3. **Plumbing.** Update `PeerSimulator/Run.hs`, `PointSchedule.hs`
   (`RunGenesisTestResult`), `Genesis/Setup/Classifiers.hs` to
   `FullStateView`, and `PointSchedule/Shrinking.hs` to `StateView blk t`.

### Step 2: Test modules (`ouroboros-consensus`)

4. **Exposable modules.** `Rollback`, `LongRangeAttack`: make tests and
   `testSuite` polymorphic in `t`, even though only `Rollback` is shipped.
5. **In-process modules.** `Timeouts`, `LinkedThreads`, `LoP`, `LoE`,
   `DensityDisconnect`, `Uniform`, `CSJ`: fix at `Internals blk` and update field
   access to go through `svInternals`.
6. **Fixed `k`.** Add exposed variants of the `Rollback` tests that use the
   fixed `k` only (see [Security Parameter](#security-parameter)). Export the
   value of `k` for use by `testgen` and the `runner`.
7. **New Praos tests.** Implement the
   [new chain selection tests](#new-praos-chain-selection-tests) in a new
   module, polymorphic in `t`, with shrinkers. Each test class can be a
   separate task. Check that they pass in-process against `cardano-node`.
8. **Suites.** In `Genesis/TestSuite/All.hs` (and the `Genesis.Tests` /
   `PeerSimulator.Tests` aggregators), keep `testSuite` at `Internals blk` and
   add `exposedTestSuite :: TestSuite blk () ExposedTestKey` containing the
   fixed-`k` `Rollback` tests and the new Praos tests. `ExposedTestKey` needs
   `KeyType`, `ToJSON` and `FromJSON` instances like `TestKey`. Check that the
   in-process `tasty` test suite still runs all tests.

### Step 3: Consumers (`cardano-node`)

Requires the `ouroboros-consensus` changes to be pushed and the
`cabal.project` pin bumped.

9. **Runner.** In `conformance-test-runner.hs`, use `exposedTestSuite` and
   `ExposedTestKey`, and build a `StateView blk ()` from the NUT's tip.
   Refuse test cases whose `k` differs from the fixed one.
10. **`testgen`.** In `conformance-test-gen.hs`, generate and list only
    `ExposedTestKey`s, and record `k` in the output.
11. **NUT configuration.** Add genesis and node configuration files with the
    fixed `k`, and document starting the NUT with them.

### Step 4: Verification

12. Run the in-process consensus test suite and confirm the test count only
    grows by the new tests.
13. Add a negative check: confirm that adding an in-process test (e.g.
    `Timeouts`) to `exposedTestSuite` fails to compile, then remove it.
14. Run `testrunner.sh` (via `nix develop`) on test cases of each exposed
    class against a NUT started with the shipped configuration, including a
    failing case that exercises shrinking.

## Open Questions

- `ExposedTestKey` versus reusing `TestKey` with a separate lookup: a separate
  key type means serialized test cases cannot refer to in-process tests, which
  seems desirable, but changes the on-disk key namespace. Bump `TestVersion`
  for affected tests if keys change.
- `Condense (StateView blk t)`: exposable tests' failure output only needs the
  selected chain. Either give the instance a `Condense t` constraint, or print
  internals only for `FullStateView`.
- The value of the fixed `k`. It must be small enough for fast test cases,
  and large enough that `Rollback` and the new tests remain meaningful.

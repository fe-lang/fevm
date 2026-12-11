# fevm

`fevm` is an EVM written in [Fe](https://github.com/argotorg/fe) and compiled
to native code by Fe's native backend (Sonatina and Cranelift). It implements
Osaka, the current mainnet fork, and Amsterdam, the next: every opcode and
precompile, and the state transition of one transaction, by the rules of the
fork a host selects. It passes all 14,640 runnable Osaka and 16,883 runnable
Amsterdam state tests of execution-spec-tests `tests@v21.0.2`. It also drives
Fe's native compiler, standard library and language development with a real
systems program.

## Layout

The repo is a Fe workspace:

- `ingots/evm`: the interpreter library and the `fevm` CLI
- `ingots/precompiles`: the precompiled contracts, which Amsterdam keeps
- `ingots/rlp`: RLP encoding and strict decoding
- `ingots/chain`: the chain layer, which decodes, validates and imports
  blocks, or validates one from a witness
- `native/client`: a Rust client for `fevm serve`, the session mode
- `native/conformance`: the Ethereum state and blockchain test drivers, and
  `fevm_lazy`, which runs state tests again over a lazy world and validates
  each block of a blockchain test statelessly, or over a store of trie nodes
  by path, beside its import
- `native/differential`: frame and state comparisons against revm
- `native/bench`: state-test benchmarks against revm and evmone
- `native/soak`, `native/fixtures`, `native/arith`: resident-memory,
  allocation-failure and compiler arithmetic checks
- `native/tools`: the acceptance suite, the state-test and benchmark runners and
  fevm's other checks written in Fe
- `native/bootstrap.py`: the pinned compiler build

The interpreter depends on [swisstable](https://github.com/fe-lang/swisstable)
for growable hash tables and [keccak](https://github.com/fe-lang/keccak) for
Keccak-256; `ingots/evm/fe.toml` pins both to Git revisions. The precompiles'
field, curve and pairing arithmetic is [curves](https://github.com/fe-lang/curves),
pinned in `ingots/precompiles/fe.toml`; `ingots/precompiles` keeps their input
encodings and gas.

## Building

fevm needs Fe master `c7224f72a`
([argotorg/fe#2129](https://github.com/argotorg/fe/pull/2129)) with its pinned
Sonatina and Rust 1.99.0.
[`native/toolchain.json`](native/toolchain.json) records the revisions and lock
hash, and bootstrap builds that compiler. Native hosts are x86_64 Linux and
AArch64 macOS.

```sh
python3 native/bootstrap.py --out native/out/toolchain --toolchain 1.99.0
native/out/toolchain/bin/fe build . --backend native --ingot fevm -O 2 --out-dir out
```

## CLI

`fevm [--fork osaka|amsterdam|bogota[+EIP|-EIP]...] <hex-bytecode> [hex-calldata]`
runs the code once in an empty world with default call and block values, by
the rules of the fork or pin it names (Osaka without `--fork`). It prints the returned bytes, or
the top of the stack as a 32-byte word, or `empty`. On failure it prints the
status name (`revert` with the revert data) and exits with the status code.

```sh
./out/fevm 0x600260030100        # PUSH1 2; PUSH1 3; ADD; STOP
0x0000000000000000000000000000000000000000000000000000000000000005
./out/fevm 0x602a5f5260205ff3    # RETURN 32 bytes
./out/fevm 0x5f3500 0x1234       # CALLDATALOAD
./out/fevm 0x01                  # stack_underflow, exit 10
./out/fevm --fork amsterdam 0x600160026003e88e50   # EXCHANGE, then POP: 1
```

`fevm serve` keeps one world and answers binary requests on stdin: settings,
block values, account and storage writes and reads, transactions that commit
or only simulate, snapshots and reverts. It is how programs not written in Fe
use fevm; [`native/client`](native/client/README.md) has a Rust client and
the protocol.

### Bogota proposals

`bogota` enables the hegota-devnet-0 proposals. Use `+EIP` to add a proposal
and `-EIP` to remove one. The resulting set must match a compiled rule set.

```sh
./out/fevm --fork bogota 0x00
./out/fevm --fork bogota+7906 0x00       # Reports the built rule sets.
./out/fevm --fork bogota-7851+8298 0x00
```

| Built rule set | Alias |
|---|---|
| `bogota` | `hegota-devnet-0` |
| `bogota-7851+8298` | `bogota-eip8298` |
| `bogota+4758+7906+8250+8253+8272` | `bogota-provisional` |

## Library

### Transactions

An `Evm` holds a world across transactions, with the allocations they
reuse (frame memory, stacks and child frames, the journal and a transaction's
tables):

```fe
var evm = Evm::new(world, Config::osaka())
let receipt = evm.transact(request, block, mut tracer)
let balance = evm.world().balance(address)
```

`transact` runs one transaction and keeps its changes; `simulate` runs it the
same way and keeps none; `validate` only checks that it could be included,
and gives the validity code, or as an error the host status that stopped the
checks. Between transactions a host reads the world with `world()` and writes
it with `world_mut()`; `set_world` and `into_world` replace it and take it
back.

- `WorldState` holds accounts, code, storage and block hashes. Set up accounts
  with `set_balance`, `set_nonce`, `set_code` and `storage_store`, and block
  hashes with `set_block_hash`. `try_clone` copies the world, so a host can
  keep a snapshot and return to it.
- A `TxRequest` holds a `TxEnv` (envelope kind, signed chain ID, recovered
  sender, recipient or creation flag, nonce, gas limit, fee fields, value) with
  owned calldata or initcode, access-list entries, blob hashes and EIP-7702
  authorizations. fevm takes the recovered sender; decoding and checking
  signed envelopes belongs to the host.
- `BlockEnv` holds the block's values and the chain ID.
- `Config` holds the host's settings, which `set_config` changes between
  transactions: the fork, the EIP-170 and EIP-3860 code
  size limits, EIP-7825's 2^24 gas cap, and the chain ID, nonce, base fee and
  EIP-3607 sender checks. `Config::osaka()` and `Config::amsterdam()` are
  mainnet's; Amsterdam raises the code size limits (EIP-7954), and from it
  the cap bounds a transaction's execution gas, the gas past it being state
  gas (EIP-8037). A test harness may raise the limits or skip the checks; a
  transaction priced below the base fee then pays its own price and no
  priority fee.
- `tracer` watches the transaction run (below); `()` traces nothing.

An invalid transaction changes nothing and returns a receipt whose
`invalid` field names the reason. A valid one buys its gas, increments the
sender's nonce, warms the sender, recipient, coinbase, precompiles and access
list, applies its authorizations, runs the call or creation, charges at least
the EIP-7623 calldata floor, refunds unused gas and the capped refund, pays the
priority fee, and deletes self-destructed new accounts and touched empty
accounts. The receipt has the status, gas used and refunded, the gas it adds
to the block's totals (from Amsterdam, execution gas before refunds and state
gas apart), the created contract's address, the output and the logs. A host failure (allocation,
balance overflow, unavailable state) undoes the transaction and reports that status.

`Evm::new` holds a complete world. `Evm<S>::over(source, config)` starts from
an empty one and reads the state from `source`, a `StateSource`, where the
specification first reads it: an account once its access is paid for, a slot
at SLOAD or SSTORE, code only where its bytes are needed, and a block hash at
BLOCKHASH. The world keeps what it read and has no `world_mut()`;
`source()`, `source_mut()` and `into_parts()` reach the source, and
`Block<S>::begin` runs a block over it. A source that cannot tell fails the
execution with `state_unavailable`. `WorldSource` serves a complete world as
a source, for tests.

### Blocks

A `Block` runs a block's transactions on an `Evm`'s world, which it holds
from `begin` to `finish` or `abandon`:

```fe
var block = Block::begin(evm, env, parent_hash, parent_beacon_block_root)
let receipt = block.transact(request, mut tracer)
let (evm, finished) = block.finish(withdrawals)   // or: let evm = block.abandon()
```

`begin` records the parent hash for BLOCKHASH and makes the system calls
that store the parent beacon block root (EIP-4788) and the parent hash
(EIP-2935), except for the genesis block, which has no parent. `transact`
runs a transaction if the block has the gas and blob gas left for it
(`Config` has the fork's blob limit), and its receipt has the cumulative gas
used; `simulate` tries one without counting it. `finish`
credits the withdrawals (EIP-4895), collects the block's requests (EIP-7685):
the deposits its transactions logged (EIP-6110) and those the withdrawal and
consolidation request contracts return to their system calls (EIP-7002,
EIP-7251; from Amsterdam the builder request contracts too, EIP-8282). It
returns the `Evm`, and a `BlockOutput` with what the header commits to apart
from its Merkle roots: gas used (from Amsterdam the larger of execution and
state gas, EIP-7778), blob gas used, the logs bloom, the requests with their
hash, from Amsterdam the block's access list (EIP-7928) with its hash, and
the block's changes. A block whose request contract is missing or fails,
whose deposit contract logged a malformed deposit, or whose access list is
too large for its gas limit gives a `BlockError` instead, and `finish` undoes
it.

The access list is built as the block runs. A read is noted where its gas has
been paid, the point at which an account or slot is warmed, and stays through
reverts. Changes are not tracked as they are written: when a transaction
ends, the journal's surviving entries name what it changed with the values it
began with, so a write that restored a value counts as a read. Outside a
block, and in a simulation, nothing is recorded.

The block's changes (`BlockChanges`) are each account it changed, with
whether it existed and the balance, nonce and code it changed as they were
before, each storage slot it changed with its value before, and the
BLOCKHASH entries `begin` wrote. The values after are the world's, and may
be those before. Code changes only on an account without code or with an
EIP-7702 delegation, so the code before is none or a delegation. A host
persists the changes or computes the state root from them, and undoes the
block with them. They come from the journal in the same pass as the access
list, when each transaction, system call or the withdrawals end, and only a
`Block` records them. A transaction whose changes cannot be recorded for
want of memory is undone and fails as a host failure, so the changes always
undo the block:

```fe
let Result::Ok(output) = finished else { return }
for account in output.changes.accounts() {}   // account.address, .existed, .balance, .nonce, .code, .stored, .cleared
for slot in output.changes.slots() {}         // slot.address, .slot, .value
output.changes.undo(mut evm.world_mut())      // the world as it was before `begin`
```

`abandon` undoes the block as it stands. `Block` does not check a header
against its parent, decode transactions or compute Merkle roots; a `Chain`
does these.

### Chain

`ingots/chain` (`fevm_chain`) imports blocks as a client does, from their
RLP. A `Chain` holds an `Evm` on the world after its head block, the state
trie of that world (`StateTrie`), the forks by activation time (`Schedule`,
each fork a `Config` with its blob schedule) and the chain ID:

```fe
var schedule = Schedule::new(Config::osaka())
schedule.add(timestamp: 15_000, bpo1)
var chain = Chain::new(world, schedule, chain_id: 1, genesis: Header::decode(genesis_rlp).unwrap())
match chain.import(block_rlp, mut tracer) {
    Import::Valid(imported) => {},   // imported.receipts, imported.output
    Import::Invalid(reason) => {},   // the rule the block breaks
    Import::Failed(failure) => {},   // a host failure: no verdict
}
let head = chain.head().hash
let root = chain.state_root()   // the head's, from the trie
```

`import` follows the specification's `execute_block`: it rejects a block
whose RLP is longer than EIP-7934's limit, decodes the block, checks its
header against the head's by the rules in force at its timestamp and that it
has no ommers, then runs its transactions through `Block`, decoding each and
recovering its sender as it comes to it (`tracer` sees them run), credits
its withdrawals, and
compares the gas used, the transactions, state, receipts and withdrawals
roots, the logs bloom, the blob gas used, the requests hash and, from
Amsterdam, the access list hash with the header's. A valid block becomes the
head, and `Imported` has its receipts and `BlockOutput`. `InvalidBlock` names
the first rule an invalid block breaks; a host failure (an allocation, a
balance past 2^256, a blob base fee too large to compute) is no verdict on
the block.
Either leaves the world and the head as they were: the chain undoes the
block from its changes.

The state root is kept incrementally. `Chain::new` builds the trie of the
whole world once. After each block the chain sets in it each account and
slot the block's changes name, as the world holds it, and the root rehashes
only their paths; a block rejected after it ran is undone and its keys set
again. An account that settlement deleted and the block made again has its
storage cleared in the trie first (`AccountBefore.cleared`). The trie holds a
node for every account and slot of the world with its hash, besides the
world itself: about 100 MB more for 100,000 accounts of 10 slots, a third of
what that world takes. A trie that an allocation failed is rebuilt from the
world before the next block. `state_root(world)` computes the root of a
whole world in one pass.

A host that keeps the state in its own storage does not use `Chain`, but
the steps `Chain::import` and `validate` share, in order: `decode_block`,
`checked_env` against the parent's header, `run` on an `Evm` over the
host's `StateSource`, `write_changes` into a partial trie of the parent's
state over the host's `NodeSource`, `StateTrie::root`, and `mismatch`. The
keyed setters (`set_account_keyed`, `set_slot_keyed`,
`clear_storage_keyed`) take keccak256 of addresses and slots, as a store
that holds no preimages has them.

`StateTrie<N>::partial(root, source)` is the trie of a state root and a
`NodeSource`, which gives the RLP of a node by where it stands (`NodePath`:
the owner account's key for a storage trie, the depth and the path's
nibbles) and its hash, and checks that hash: a witness's `Nodes`, each held
once by its hash and marked when read, or a store keyed by path. Each
subtree the trie has not read is its hash, and a read or a change reads the
nodes on its path, so it hashes only what changed. A node it needs and the
source does not hold, one that is malformed, or a read the source fails, is
a `TrieFault`, after which the trie gives no root.

For a store that keeps trie nodes by path, `StateTrie::changed_nodes` gives,
after the root, what the trie's changes did to the nodes its source held,
in their order of application:

- `cleared`: each account whose storage trie the store holds and the trie
  dropped whole, by clearing it or removing the account, never one whose
  storage the trie made. A store range-deletes the account's nodes and its
  flat storage rows under its key, since the trie need not have read them.
- `deletes`: each place it read a node at where no node reached by its hash
  stands now.
- `puts`: each node reached by its hash, a root or one of 32 bytes or more,
  that is not the node read at its place.

The trie records where each node stood as it reads it, since `insert` and
`remove` move nodes; a subtree it never read never moves. The changes are
against the store as it was when the trie was made, so a caller that applies
them makes a new trie for the next block.

The chain has one head: a block whose parent is not the head fails header
validation, so side branches and reorganizations are left to a host. Forks
before Osaka are not implemented.

### Stateless validation

`validate` judges a block as `Chain::import` does, from the block, its
parent's hash and a `Witness`, holding no other state:

```fe
var witness = Witness::new()
witness.node(rlp)       // a node of the parent's state trie
witness.code(code)      // the code of an account
witness.header(rlp)     // the parent's header, or an ancestor's
match validate(block_rlp, parent_hash, mut witness, schedule, chain_id: 1, mut tracer) {
    Verdict::Valid(validated) => {},   // validated.header, .receipts, .output
    Verdict::Invalid(reason) => {},    // the rule the block breaks, as `Chain::import` names it
    Verdict::Witness(lack) => {},      // the witness cannot decide the block
    Verdict::Failed(failure) => {},    // a host failure: no verdict
}
```

A witness holds trie nodes, codes and headers, each by its keccak256, added
in any order, extras allowed. `validate` checks the block's size and
decoding, takes as its parent the header that hashes to `parent_hash`, and
checks the block's header against it: a block whose own parent hash is
another fails as it does in `Chain`. It runs the block over a world that
reads the parent's state from the witness: accounts and slots from the
partial state trie of the parent's state root, code by its hash, and for
BLOCKHASH the hash of an older block by walking back from the parent, one
header a block, only as far as asked. Of each ancestor it reads only the
first field, its parent's hash, so an ancestor need not be an Osaka header.
It then sets the block's changes in that trie and compares the roots and
values with the header, sharing `Chain`'s code for each step. `Valid` means
the block is valid if its parent is. A node, code or header the run needs
and the witness lacks, or a malformed node, is `Verdict::Witness` with the
first of them (`Lack`); an allocation failure is `Failed`. `validate`
leaves each item it read marked in the witness: the nodes on the paths the
block read or changed, the code it ran, the parent's header and the
ancestors' a BLOCKHASH needed, so a host can cut a witness down to what a
block used. It uses no file, process, network or clock.

### Forks

`Rules` gives each fork's rules as associated constants. Osaka and Amsterdam
select their defaults through `FORK`.

```fe
pub trait Rules {
    const FORK: Fork
    // EIP-7843: SLOTNUM pushes the slot number.
    const SLOTNUM: bool = Self::FORK.since(Fork::Amsterdam)
    // EIP-2929 and EIP-8038: the first access of an account in a transaction.
    const COLD_ACCOUNT_ACCESS: u64 = if Self::FORK.since(Fork::Amsterdam) { 3000 } else { 2600 }
    // ...
}

pub struct Amsterdam {}
impl Rules for Amsterdam { const FORK: Fork = Fork::Amsterdam }
```

`Evm`'s `transact`, `simulate` and `validate`, and `Vm::run`, match `Config.fork` once and
run code generic over its `Rules` type, as they are over the tracer. Each fork
compiles to its own interpreter, with its rules folded into its code: Osaka's
dispatch table sends SLOTNUM and DUPN to the invalid opcode path, and its code
has no state gas in it. A host may switch forks between transactions; the
world and the `Evm`'s allocations are the same for every fork.

#### Pins

Each pin after Amsterdam names a set of proposal revisions. In
`ingots/evm/src/fork.fe`, each `Proposal` implementation declares the rules and
resources of one revision. The pin lists those types over the Amsterdam base
and supplies its selector through `AmsterdamAt`.

```fe
pub type HegotaDevnet0 =
    With<Eip8141At4ac9c0fd, With<Eip7851At3e077bf4, With<Eip8151At78597b80, With<Eip8483At05c188b0,
    AmsterdamAt<{Fork::HegotaDevnet0}>>>>>
```

`With` takes the union of enabled switches and resource claims. Two revisions
cannot claim the same opcode, transaction type, execution request type, address
or EIP number. Nonzero settings for the same scalar must agree. The
interpreter checks those constraints during compile-time evaluation. For
example, composing EIP-7851 and EIP-8298 fails because both claim opcode `0xa7`.
The standalone [negative example](compile-fail/proposal-opcode-conflict) shows
the compiler error.

To pin a different revision, add its `Proposal` implementation and list it in
the new pin. The interpreter reads the resulting `Rules` constants, such as
`FRAME_TX`, `SETSELFDELEGATE` and the registration contract addresses.

| Pin | Proposals | Selector (`--fork`, session and case byte) |
|---|---|---|
| `HegotaDevnet0` | the execution scope of hegota-devnet-0: EIP-8141 (4ac9c0fd), EIP-7851 (3e077bf4), EIP-8151 (78597b80), EIP-8483 (05c188b0 / sys-asm#60 e00c527) | `hegota-devnet-0`, 2 |
| `BogotaEip8298` | `HegotaDevnet0` with EIP-8298 (SETCODEFROM, 43032fdb) in place of EIP-7851 | `bogota-eip8298`, 3 |
| `BogotaProvisional` | `HegotaDevnet0` with EIP-7906, EIP-8250, EIP-4758, EIP-8253 and EIP-8272 | `bogota-provisional`, 4 |

The session and case bytes 0 and 1 are Osaka and Amsterdam.

`ingots/evm/src/frame.fe` holds the encoding of a frame transaction, which is RLP with keccak256,
behind `FrameTx::decode`, `encode`, `sig_hash` and `tx_hash`.

### Tracing

A tracer is any type that implements `Tracer`, whose hooks do nothing by
default:

```fe
pub trait Tracer {
    fn step(mut self, _ step: Step, stack: MemSlice<u256>) {}
    fn enter(mut self, _ call: CallStart, input: MemSpan) {}
    fn leave(mut self, _ call: CallEnd, output: MemSpan) {}
}
```

`step` runs before every opcode with its pc, the gas, stack depth and memory
size, the call depth, and the frame's stack, top word last. It runs before the
opcode's checks, so the stack may hold fewer words than the opcode needs.
`enter` runs when a call or creation enters its frame (opcode, caller, target,
value, gas, input) and `leave` when it leaves (status, gas left, output), the
transaction's own message included. `transact` is generic over the tracer, so
`()` compiles to the same code as an interpreter without hooks. `Trace` is a
tracer that records the steps, the calls or both; `fevm serve` uses it.

### Statuses

`ingots/evm/src/status.fe` defines every status with its name
(`write_status_name`, `write_invalid_name`):

| code | name | kind |
|---|---|---|
| 0 | `success` | EVM outcome |
| 19 | `revert` | EVM outcome |
| 10, 11 | `stack_underflow`, `stack_overflow` | exceptional halt |
| 15, 16, 17, 18 | `out_of_gas`, `invalid_jump`, `invalid_opcode`, `return_data_oob` | exceptional halt |
| 23, 24, 25 | `static_write`, `code_prefix`, `precompile_failure` | exceptional halt |
| 27 | `address_collision` | exceptional halt (creation transactions) |
| 21, 26, 29 | `host_allocation`, `balance_overflow`, `state_unavailable` | host failure |

Exceptional halts consume all of a frame's gas. Host failures abort the whole
execution; EVM code never sees them. Validity codes (`VALID` and
`INVALID_*`, such as `nonce`, `intrinsic_gas`, `chain_id`) are in the same
file.

### Frames

`execute` and `execute_vm` run one frame's code against a `Transaction`, the
journaled view of a `WorldState` during a transaction. `Transaction`
checkpoints nest: a child commit stays reversible by its parent, and every
frame runs under its own. `finish(commit, gas_spent)` returns the state, logs,
capped refund and net gas used. CALL and CREATE children run on an explicit
frame stack, so the 1,024-frame depth limit does not depend on the native
stack.

Every owner, from results and logs to the world, frees its memory when it goes
out of scope or is overwritten. Allocation failure is a host failure, distinct
from an EVM halt.

## Testing

```sh
native/out/toolchain/bin/fe build . --ingot fevm_tools --backend native -O 2 \
  --emit executable --out-dir native/out/tools
native/out/tools/fevm_tools accept --build native/out/toolchain/build.json \
  --out native/out/acceptance --check-only
native/out/tools/fevm_tools conformance --fe native/out/toolchain/bin/fe \
  --fixtures <execution-spec-tests>/fixtures/state_tests --out native/out/conformance
```

Acceptance runs nine stages: the workspace tests at O0, O1 and O2, CLI and
allocation-failure checks, the Osaka frame and state comparisons against revm,
a build of `fevm_tools`, the session client's tests and the arithmetic matrix
([native/README.md](native/README.md)). The
[state and blockchain test runner](native/conformance/README.md) is
separate; the 25 state tests of each fork it does not count have malformed
signatures, which fevm, given a recovered sender, never sees. [Benchmarks](native/bench/README.md) time the
evm-benchmarks state tests against revm and evmone.

### Frame transaction test facilities

Tests of EIP-8141 frame transactions have three helpers, exercised by
`ingots/chain/src/frame_sdk_tests.fe`:

- `FrameTxBuilder` (`fevm::frame_builder`) builds a type 0x06 transaction frame
  by frame, gives its signature hash, signs a secp256k1 proof frame with the
  fixed test key (private key 1, address `PRIV1_ADDRESS`) and encodes it with the
  `HegotaDevnet0` rules. It does not build keyed-nonce transactions. An ASSERT frame
  (`assert_frame`, `BogotaProvisional` only) cannot be encoded; such a
  transaction runs through `TxRequest::frame(builder.into_tx())`.
- `ProofVerifiers` is the check behind protocol verifier 0x81a3 (leanSPHINCS).
  A new `Evm` rejects every proof. A test opts in with
  `evm.set_proof_verifiers(...)` after recording claims with
  `accept_leansphincs(key, message, signature)`. This is a test oracle: it
  accepts exactly the recorded `(key, message, keccak256(signature))` and does
  not verify a signature.
- `ingot::artifacts` holds compiled contracts as hex with the source, compiler
  commit, build command, length and keccak256 of each. Fe has no compile-time
  file inclusion, and these tests avoid runtime filesystem dependencies.
  Refresh an artifact by replacing its bytes, length and hash.

`ingots/chain/src/pq_wallet_tests.fe` runs `PqWallet` in self-paid and sponsored
frame transactions, through its entry checks, and in an ordinary transaction.
It covers Fe, classic Solidity with the frame library or native `tx` members,
and Core Solidity with its typed frame library. The classic Solidity fixtures
cover the IR and legacy code generators. The Core Solidity fixtures cover
Sonatina O2 and optimized Yul, including their dispatcher errors.

Each build keeps its own bytecode-derived gas expectations. The suite also
exercises each language's earlier sample account and uses the proof oracle
described above. The [embedded artifacts](ingots/chain/src/artifacts/) record
the source and compiler used to produce the bytecode.

## License

fevm is licensed under the [Apache License, Version 2.0](LICENSE).

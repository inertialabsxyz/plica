# Devnet harness

End-to-end settlement against a live EEZ devnet: real L1, real L2, real
cross-chain dispatch, a real Uniswap V2 pool. `forge test` proves the invariants
against a mocked bridge; this proves the protocol runs on the bridge it was
designed for.

Last validated against `eez-association/eez-rollup0` at `8e8937f2` (core protocol
`143d87e`). Pin that commit rather than tracking `main`, which moves daily.

```sh
cd eez-rollup0 && git checkout 8e8937f2 && git submodule update --init --recursive
sed 's/enable_explorers: true/enable_explorers: false/' testing/kurtosis/ci-args.yaml > /tmp/eez-dev-args.yaml
KURTOSIS_ENCLAVE=eez-dev bash testing/kurtosis/start.sh /tmp/eez-dev-args.yaml

cd plica
npm install                   # prebuilt Uniswap V2 artefacts, devnet-only
bash script/install-l1.sh     # tokens, Uniswap venue, Executor (+Relayer)
bash script/install-l2.sh     # TokenRegistry, Book, both cross-chain proxies
bash script/e2e.sh all        # cow | route | unwind | all
```

The explorers are off because, with the default `ci-args.yaml`, startup fails at
its last step: Blockscout's `smart-contract-verifier:latest` cannot parse a Vyper
version string (`0.5.0b1`) and never opens its port. Every EEZ service is up by
then, so the harness would run, but `start.sh` exits non-zero.

Before trusting any failure, check that the L2 safe head is advancing (`cast block
safe --field number --rpc-url $L2_RPC`). On `8e8937f2` the L1 block builder,
rbuilder, still dies with `InconsistentProofs` after a couple of hours. After that
every L1 block is empty, the safe head freezes, and every settlement fails in a
way that looks like plica's fault. The only fix is a fresh enclave.

Addresses land in `script/deployments.env`, which is generated and gitignored.
Each installer is a fresh deployment, not an upgrade: `Executor.setL2Caller` is
one-shot, so a new `Book` needs a new `Executor`, which means re-running both.

## What the three phases settle

**`cow`** — Alice sells 2,000 USDC for at least 0.9 WETH, Bob sells 1 WETH for at
least 1,900 USDC. At 2,000 USDC/WETH they fill each other exactly: no
interactions, no solver capital, and no residue. A batch that nets to zero is the
only way to watch I11's *equality* mean something — with residue in play, an
`Executor` that ended up holding a user's unpaid tokens would look the same as
one that swept a legitimate surplus.

**`route`** — Alice sells 2,000 USDC with no counterparty. The solver's payload
carries two interactions: approve the router, then swap the pulled USDC through
the live pool with the output landing back in `Executor`. The pull precedes the
interactions, so the batch funds its own route (§9). This is the
"liquidity sourced on L1 inside a single cross-chain dispatch" claim, executed.

Measured on the `eez-dev` enclave: Alice is paid exactly
`mulDiv(2000e18, 1e18, 2100e18)` = 0.952380952380952380 WETH, `Executor` exits at
its opening balance of both tokens, and 0.044519656628329394 WETH of residue —
the Uniswap fee, which nobody in the batch has a claim on — is swept to
`windfallRecipient`, where the solver cannot reach it (I17).

**`unwind`** — a settlement L1 must reject. Alice submits a genuine intent to
sell 1,000 USDC and `Book` accepts it; the solver then reveals a batch carrying a
signature she made over **999 USDC**.

L2 cannot catch that. `submitIntent` verified a signature and then discarded it —
storing 65 bytes per intent would cost three more slots and break the two-slot
layout in §5.1 — and `_validateAndScore` never reads one, checking only the trade
against stored intent state, which matches exactly. Only `Executor._verifyAndPull`
re-deriving the digest on L1 stands in the way (I9).

The phase asserts that nothing moved — the auction still unsettled, the intent
still `LIVE`, Alice's nonce unspent on L1, and her balance, `Executor`'s and
`windfallRecipient`'s all where they started — and then the cause: replayed from
Book's L1 proxy, the payload reverts with `BadSignature(0)`.

**What it does not show on eez-rollup0 `8e8937f2`.** The reveal is never
dispatched. The composer simulates the L1 leg, sees it revert, and evicts the
transaction ("cross-chain call revert spans are not supported") before any L2
block includes it; the front returned a hash, but there is no receipt. So L2
never scores the payload and there is nothing to unwind. That is an honest
composer's filter, not a protocol guarantee, and §4 does not let the design rely
on an honest operator — so the post-dispatch unwind this phase was built to
observe is unobserved, and §13.4 is open. The phase asserts the eviction, so it
fails loudly if the stack ever starts dispatching reverting legs.

Two things worth knowing if you touch this phase. Alice must be *funded* for it
to mean anything — `_verifyAndPull` checks every signature before it pulls, so a
broke Alice yields the same "nothing moved" result whether I9 rejected the
payload or there was simply nothing to take; the phase refuses to run if her
balance is below what it sells. And the signature must be a real one over
different terms, not a malformed blob: `ECDSA.recover` reverts on malformed
input, which would fail for the wrong reason.

`minOut` on the swap is the user's payout rather than a percentage band. The
route therefore reverts precisely when the pool has moved enough to make the
batch unpayable, and the whole settlement unwinds on both chains instead of
failing later in `_pay` as an opaque token error.

## §13.2 and §13.3 are not resolved here

`Executor` requires a non-zero `windfallRecipient`, so a deployment cannot avoid
passing one. `script/dev.env` passes `0x…DeaDFee5`, chosen to belong to nobody in
this harness so that a sweep into it is visible in a balance assertion. It is not
a proposal. §13.2 asks who the real recipient should be and is still open.

`COMMIT_WINDOW` and `REVEAL_WINDOW` are read off the contract, never set by the
harness. At the current 60s placeholders a settlement has to commit, wait out the
commit phase, and land a cross-chain dispatch inside the following 60s. It does
— the Sync cadence is roughly 12s, and on `8e8937f2` the `cow` and `route`
reveals were mined 20s and 8s after `T_C` — but the margin is the reveal
window's, not a designed one. See §13.3.

Upstream `ba298c17` puts L1 timestamps on a 5s grid, which reads as if it should
move that margin. It does not apply here: the grid belongs to the embedded
dev-miner L1 (`EEZ_L1_CHAIN=testing`), and the Kurtosis topology runs a real
reth + lighthouse L1 (`EEZ_L1_CHAIN=devnet`) at 12s slots. Whether a production
L1 cadence changes the margin is part of §13.3 and is not answered here.

## Things that cost hours, in the order they will cost them

`eez-ticket-sales/docs/eez-gotchas.md` is the long version. These are the ones
this harness is shaped by.

Each note says what was observed on eez-rollup0 `8e8937f2`, because three of the
five EEZ-specific ones that shaped this harness no longer reproduce there.

**The reveal must go to the cross-chain front, not to the L2 RPC.** Still true. A
cross-chain call sent to `L2_RPC` is admitted to the ordinary pool, mined in a
live block, and reverts inside `EEZL2` on L2 with `ExecutionNotInCurrentBlock()`:
status 0, gas spent, nothing dispatched. Upstream `4095bbb4` makes the pool
refuse a transaction the composer already holds; it does not redirect a fresh
one. Only `revealAndExecute` needs the front; `submitIntent` and `commitBid` emit
no L1 call and go to the RPC.

**Nonces: one per cross-chain transaction.** The harness was built around a front
that reserved two nonces per cross-chain transaction and an `L2_RPC` whose
`eth_getTransactionCount` the front rejected. On `8e8937f2` neither reproduces:
each cross-chain transaction consumes one nonce, and the front and `L2_RPC`
reported the same pending nonce before, during and after flight. `front_nonce`
in `lib.sh` still reads from the front, which costs nothing and stays right if
the two diverge again.

**`cast gas-price` returns single-digit wei here** — 7 wei on `8e8937f2` — but
the silent drop it used to cause does not reproduce: a cross-chain call at a
7 wei fee cap and a 1 wei tip, an effective tip of zero, landed in 12 s.
`l2_gas_price` still bids `max(4× suggested, 1 gwei)` with a 10% tip. On this
stack that is margin, not a requirement.

**Assert on the effect, never on the exit code of a send.** Still true, in a new
form. §13.4 records that a previous harness captured the exit code and passed
vacuously. On `8e8937f2` the front returns a hash for a reveal that the composer
then evicts, and the sender's nonce is never consumed — so a hash proves
admission and nothing more, and the front's nonce not advancing is the only
in-flight sign. `run_auction` waits for a fact only the L1 half can produce, the
nonce its pull consumed, before asserting anything; on the `unwind` path it
asserts on the receipt and the L1 revert reason instead.

**The first outbound call through a fresh proxy no longer rolls back.** On
earlier EEZ it could execute, appear on L2, and then silently roll back on both
chains, and `e2e.sh` carried a `settle_with_retry` wrapper for it. On `8e8937f2`
it did not happen once in five full runs, three on one fresh enclave and two on
another. Each run deployed a new `Book` and `Executor`, so every `cow` reveal was
the first call through a new proxy, and no retry fired in any of the 15 phases.
The wrapper is gone. If a reveal does not settle, `run_auction` now fails at once
rather than spending three more commit windows. Upstream `344589cf` (#255), which
stops valid cross-chain transactions being evicted after a dropped bundle, is the
likely fix, but that is not established.

**Shell arithmetic is 64-bit.** An 18-decimal 2,000-token leg is 2e21 and `$(( ))`
wraps it into a plausible wrong number — the first run expected a balance of
`7751640039368425472`. `bn_add`/`bn_sub`/`bn_gt` in `lib.sh` go through Python.

**The deployer's L1 and L2 nonces start equal**, so the Nth contract on each
chain gets the same address; one run had `USDC` on L1 and `TokenRegistry` on L2
both at `0x663F…6602`. Harmless, until a debugging session reaches for the wrong
`--rpc-url` and gets a live contract and a plausible answer instead of `0x`.
`install-l2.sh` burns one nonce to keep the address spaces apart.

## Why the payload is built in Solidity

`Book` binds a commitment to `keccak256(abi.encode(d, intentIds, salt,
msg.sender, auctionId, address(this), block.chainid))`, where `d` holds four
dynamic arrays, two of them arrays of structs. `cast abi-encode` can express
that, and it is the single most likely thing here to be subtly wrong — with
`BadCommitment` as the only symptom and nothing to inspect.

`script/DevnetPayload.s.sol` builds the payload against the same struct
definitions the contract compiles against, so the two cannot drift. It runs with
no `--rpc-url` and broadcasts nothing; `e2e.sh` reads back the commitment, the
score and the ready-made `revealAndExecute` calldata, and does the sending. It
takes the L2 chain id from the environment, because offline `block.chainid` is
31337 and would silently produce a commitment no `Book` could match.

It claims the score it computes *exactly* rather than claiming low. Claiming low
would always be accepted and would test nothing; claiming exactly means a
divergence between the harness's model of §7.3 and `Book._validateAndScore`
surfaces as `ScoreOverclaimed` on the reveal.

## Signatures

`sign_intent` signs EIP-712 typed data with `cast wallet sign --data`, assembling
the domain from `name`, `version`, `chainId` and `verifyingContract` — which is
the only thing a wallet can do. Both chain-dependent fields are read back off the
chains rather than taken from `deployments.env`, and the result is checked twice:
`Book.submitIntent` verifies it against `book.domainSeparator()` on L2, and
`Executor` verifies it again on L1, which is the check that survives a
compromised L2 (I9).

`install-l2.sh` asserts `book.domainSeparator() == executor.domainSeparator()`
across the two chains before any intent is signed. That assertion is the reason
this harness exists: `Book` used to scope its domain to whatever address it was
constructed with, and the Foundry fixture's `IdEEZ` derives a cross-chain proxy
as the identity — so the address `Book` dispatches to and the address the
signature is scoped to were the same address in every test, and different
addresses on every real bridge.

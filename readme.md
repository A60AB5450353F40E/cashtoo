# Cashtoo: Eltoo Channels on Bitcoin Cash

    Author: bitcoincashautist, mainnet_pat
    Last Edit Date: 2026-11-29 (revision 3.2)

**Abstract.** The Lightning Network (LN) invalidates superseded channel states by punishment: the party who broadcasts a stale state forfeits the channel balance. This requires asymmetric, per-state "toxic" data, forbids channel extension beyond two participants, and forces fee estimation at signing time. The simpler construction, eltoo, replaces punishment with supersession — any later state may respend any earlier one — but it has remained undeployed on Bitcoin (BTC) because it requires `SIGHASH_ANYPREVOUT`, which is still unactivated.

Bitcoin Cash (BCH) has had an equivalent capability by composition since 2018: Lundeberg showed in 2019 that `OP_CHECKDATASIG` covenants emulate `SIGHASH_NOINPUT`, naming eltoo as the application. In this work, we present a compact, validated construction of that capability, without any sighash change. An *outpoint-free authorisation* is obtained by combining `OP_CHECKDATASIG` over a contract-constructed message with native introspection over the spending transaction, giving floating transactions ergonomically rather than by preimage surgery. Channel state is held in a mutable CashToken NFT, which makes the channel address stable, the state unforgeable, and the watchtower payload a single non-toxic tuple of constant size.

The resulting construction is simpler to implement than LN, permits extension beyond two participants, removes fee estimation from the signing path, and requires no consensus change.

**Keywords:** Blockchain · Payment Channels · Layer 2 · Eltoo · CashTokens · Introspection · Bitcoin Cash.

## Introduction

The name is a portmanteau of Bitcoin *Cash* and *eltoo*.

Layer 2 protocols are built on one primitive: the ability to make an old state unenforceable. Bitcoin's original `nSequence` replacement was never consensus-enforced, so every deployed protocol solves it differently. The Lightning Network[\[1\]](https://lightning.network/lightning-network-paper.pdf) solves it with punishment: each channel state carries a revocation key for the state before it, and publishing an old state forfeits everything. Decker & Wattenhofer[\[2\]](https://tik-old.ee.ethz.ch/file/716b955c130e6c703fac336ea17b1670/duplex-micropayment-channels.pdf) solve it with decrementing timelocks in an invalidation tree.

Both are workable and both are awkward. Punishment introduces *toxic information*: each party stores data per state that must not leak, and must respond differently depending on which state the counterparty broadcast. That asymmetry is also what limits LN to two participants, since reacting to a misbehaving peer is combinatorial in a larger group.

eltoo[\[3\]](https://blockstream.com/eltoo.pdf) removes the asymmetry. No state is punished; every state is simply superseded by any later one. Both parties hold identical data, only ever the latest tuple, and no secret exists whose leak costs funds. Reaction is uniform regardless of which state is attacked, the protocol extends to $N$ participants, and fees are added at broadcast rather than estimated at signing.

It also needs transactions that can bind to any previous output with a matching script: `SIGHASH_NOINPUT`, later folded into `SIGHASH_ANYPREVOUT`[\[4\]](https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki). Eight years after the eltoo paper, APO remains unactivated and eltoo remains a specification.

BCH took the other path. It declined SegWit and deployed capabilities instead: `OP_CHECKDATASIG`[\[5\]](https://documentation.cash/protocol/forks/op_checkdatasig.html) in 2018, native introspection[\[6\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md) and 64-bit integers[\[10\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Bigger-Script-Integers.md) in 2022, CashTokens[\[7\]](https://cashtokens.org/docs/spec/chip) in 2023, targeted VM limits[\[8\]](https://github.com/bitjson/bch-vm-limits/) and 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) in 2025, then bounded loops[\[11\]](https://github.com/bitjson/bch-loops), functions[\[12\]](https://github.com/bitjson/bch-functions), bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) and P2S[\[14\]](https://github.com/bitjson/bch-p2s) in 2026.

The composition was known before it was practical. In 2019 Lundeberg[\[21\]](https://gist.github.com/markblundeberg/79db7714c38bbba114dc192324f8382b) showed that `OP_CHECKDATASIG` covenants emulate `SIGHASH_NOINPUT` on BCH: the owner signs only the output-committing suffix of the sighash, anyone supplies a covenant signature over the full preimage, and the input references float. He named eltoo as the application, including a variant where the owner signs additional data outside the transaction — avoiding eltoo's locktime repurposing, as this construction does. Strictly, the primitive needed only `OP_CHECKDATASIG` and the string opcodes, live since 2018. What was missing was ergonomics: the preimage had to fit a 520-byte stack item, capping the script near 361 bytes without `OP_CODESEPARATOR` tricks; every field cost `OP_SPLIT` arithmetic; and state had to live in the script, moving the address each update.

Checkdatasig, native introspection and CashTokens are what make this construction **compact**. Checkdatasig lets signers authorise a Script-built message. Introspection lets the contract verify the *shape* of the transaction that spends it. CashTokens provide an unforgeable per-channel identifier and a commitment holding channel state on a UTXO whose address never changes. Together they let a signature authorise a **state** rather than a transaction, which is what `SIGHASH_NOINPUT` was for.

## Comparison With a Lightning Port

The intuitive approach is to port LN to BCH. It does not pay.

| Property | LN ported to BCH | This construction |
|---|---|---|
| Invalidation | punishment | supersession |
| Stored state | per-state, asymmetric, toxic | latest tuple only, symmetric, non-toxic |
| Watchtower data | $O(n)$, leak-sensitive | $O(1)$, safe to hand to strangers |
| Reaction | state-specific breach remedy | one uniform rebind |
| Participants | 2 | 2, extensible |
| Fee estimation | at signing | at broadcast |
| New consensus rules | none | none |

Introspection does not help an LN port, because revoking a commitment is not a matter of constraining a transaction's shape. It is a matter of holding a key the counterparty must avoid.

The mechanism here gives the primitive APO provides, by composition:

- **Authorisation is outpoint-free.** A datasig signs a message the contract rebuilds, and introspection checks the transaction against it. The signature never sees an outpoint.
- **State survives update-and-return.** It lives in an NFT rather than in a script, so the address is constant and the covenant only compares a locking bytecode to itself.

## Dependencies

CHIPs are named by the year and month drafting began plus a title, so the number alone is not unique.

Required by the protocol:

| Capability | Since | Role |
|---|---|---|
| `OP_CHECKDATASIG`[\[5\]](https://documentation.cash/protocol/forks/op_checkdatasig.html) | 2018 | outpoint-free authorisation |
| Native introspection[\[6\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md) | 2022 | transaction-shape enforcement |
| 64-bit script numbers, CHIP-2021-03[\[10\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Bigger-Script-Integers.md) | 2022 | satoshi and token amounts in the settlement hash |
| CashTokens mutable NFT[\[7\]](https://cashtokens.org/docs/spec/chip) | 2023 | channel identity, state, fixed address, enforced burn |
| `OP_CHECKSEQUENCEVERIFY`[\[15\]](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki)[\[16\]](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki) | 2016 | the settlement delay |

CashTokens have a substitute. State could live in the script, as a simulated-state covenant that advances its own script hash. That costs a moving address, per-state script matching and an $O(n)$ watchtower payload. The rest of this paper assumes the NFT.

Introspection also has a substitute: the preimage-revelation covenants of [\[21\]](https://gist.github.com/markblundeberg/79db7714c38bbba114dc192324f8382b), at the cost of the 520-byte stack-item limit, per-field parsing, and no access to other inputs' prevout values — which is what this construction's batch coverage relies on. The tables list what this implementation requires, not the minimum for eltoo on BCH.

Used by this implementation, required by none of the protocol:

| Capability | Since | Why used | Cost of omitting |
|---|---|---|---|
| Targeted VM limits[\[8\]](https://github.com/bitjson/bch-vm-limits/) | 2025 | operation-cost budget for the settle loops | fixed, small `n` |
| Bounded loops[\[11\]](https://github.com/bitjson/bch-loops) | 2026 | variable `m`, `n` | counts as constructor arguments, checks unrolled |
| Functions[\[12\]](https://github.com/bitjson/bch-functions) | 2026 | shared termination check | duplicated body |
| P2S[\[14\]](https://github.com/bitjson/bch-p2s) | 2026 | lifts the 1,650-byte unlocking standardness limit, needed only for heavily padded `Settle` | direct-to-miner for such settles |
| Bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) | 2026 | nothing | nothing |
| 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) | 2025 | nothing | nothing |

`Setup` needs none of the 2025–2026 capabilities. The P2S output type itself is unused: the covenant only compares bytecodes to each other or to a constant, so the address type is irrelevant to correctness.

## The Channel Primitive

Two contracts, both P2SH32 for compactness and collision resistance. Compiled code is 85 bytes (`Setup`) and 306 (`Ledger`) before constructor arguments; with arguments, both redeem scripts exceed P2S's 201-byte locking-bytecode cap, so P2SH is forced regardless of preference. P2SH20 works unchanged, but its 160-bit hash gives only about 80 bits of collision resistance, where P2SH32 gives 128; P2SH32 is the construction. Both take the category as `bytes33`, so the SDK rejects a bare 32-byte category at instantiation rather than silently building a channel that only both parties together could close. The appendices are the canonical source of both contracts; compile them with `cashc`.

**`Setup`** holds the funded pot. `Close` requires both parties' signatures over the real transaction. `Trigger` requires two datasigs over the state-0 commitment fixed at construction. The trigger exists only to defer the settlement timelock: if the funding output carried the settle branch, the clock would start at funding and an idle channel would expire. One hop of indirection means the clock starts only when a state is broadcast.

**`Ledger`** holds the pot after triggering, with `Update`, `Settle` and `Close`. Its state is a 36-byte NFT commitment:

$$
\underbrace{c}_{\text{counter, }4} \;\Vert\; \underbrace{d}_{\text{settlement digest, }32}
$$

The token category is the channel identifier. It is required on both the spent and the created UTXO of an update, so it authenticates the channel far more strongly than an address, which anyone can forge by airdrop. Thirty-six bytes fits the original 40-byte commitment limit.

`Update` is a ratchet. It requires $c_{next} > c$, preserves the pot, the bytecode and the NFT, and rotates the commitment to $c_{next} \Vert d_{next}$. It moves no value.

`Settle` rebuilds a preimage over the consumed input prefix $\[0..m)$ and the produced output prefix $\[0..n)$, and requires its hash to equal $d$, gated on `this.age >= delay`. It takes **no signature**: $d$ is a hash, so building a matching transaction requires already knowing the state, and the unforgeable NFT is what makes $d$ trustworthy. Anyone holding the shape *and whatever it asks for* can settle it — normally just a fee coin.

The preimage commits each covered input's prevout **value and category**, and each covered output's full serialization. The contract bounds the transaction: $\text{inputs.length} \le m + 1$ and $\text{outputs.length} \le n + 1$, with any uncovered slot required tokenless — room for at most one BCH fee input and one BCH change output, and nothing else. Coverage of this ledger's own prevout fields and burn output follows without explicit checks: the identity check puts a token on input $i$ and the termination check puts the burn at output $i$, so neither can occupy the tokenless uncovered slot; hence $m > i$ and $n > i$ are implied. (The implication depends on those two checks and the tokenless checks together; the code comments name them.)

Three properties follow. **Input position is contract-enforced**: the preimage commits this ledger's prevout value and category at index $i$; exactly one mutable NFT of the category exists, and the identity check requires the spending input to carry it, so the digest matches only if this ledger really sits at $i$. Two independently signed single-channel states cannot share a transaction. **Every token-bearing input and output is covered**, because the only uncovered slots are tokenless — so in a batch *every* channel's preimage holds *every* pot, and each signer's balance check sees the whole batch without a coverage convention. A tokenless coin can still take the fee slot whatever its script; the payout-uniqueness rule in Appendix C guards against that. **The balance check is self-contained arithmetic**: because input values are committed, a signer checks $\sum \text{outputs}\[0..n) = \sum \text{input values}\[0..m) - \text{fee}$ from the preimage alone. The arithmetic needs no external context; the *judgment* — which covered inputs are pots, what each party is owed across a batch, who can supply what the shape asks for — does, and stays with the signer (Appendix C).

`Close` requires both parties' signatures over the real transaction. It is the only path where a pot-funded fee needs no pre-agreement; on `Settle` the fee must be part of the signed shape.

`Settle` and `Close` burn the NFT explicitly. The output at the spending input's own index must carry it, still mutable, to `OP_RETURN` with zero value. Genesis creates exactly one mutable NFT and no fungibles; a mutable NFT without minting capability has at most one descendant, so pinning that descendant leaves no room for a survivor, including an immutable downgrade.

## Transaction Flow

### Preparation

The order matters: a funding signature released before the trigger datasigs are held is a hostage. The steps:

1. Agree the pot, `delay`, the initial split, and the `vout:0` coin whose txid is the category.
2. Instantiate `Ledger`. Build the state-0 settlement shape and its digest. Instantiate `Setup`.
3. Exchange the **trigger datasigs**, and verify the one received.
4. Build the funding transaction, which **is** the genesis. Before signing, each party checks its inputs and its outputs: the `vout:0` coin whose txid is the category is among the inputs, with at least one coin of its own and none that it did not agree to spend; there is exactly one token output, the mutable NFT of the category, on the `Setup` address, holding **exactly** the pot that state 0 commits; its own change is among the outputs, for the full amount due: its inputs less what it agreed to put into the pot and the fee; no fungibles. A party whose initial balance is zero still contributes a coin, reclaimed as change.
5. Exchange funding signatures, each over its own inputs with `SIGHASH_ALL | SIGHASH_UTXOS`. **Release yours only after step 3.**
6. Broadcast and confirm. A party treats the channel as open when its own funding input is spent in a confirmed transaction — not by the txid, which the other party can re-roll, nor by finding the token.

Because the pot is inside every digest, the funding amount must be exactly the pot; one satoshi off bricks state 0. The input check in step 4 is load-bearing: a funding transaction that spends the category's `vout:0` coin is the one transaction in which the category can come into being, so nobody can hold a minting NFT of it afterwards. The own-coins and change clauses bind a wallet that signs a counterparty-proposed funding — without them, a proposal can spend extra coins of yours, or return less change than is due, and take the difference as its own change; a wallet that builds the funding itself enforces them by construction. Whoever holds the other party's funding signature can broadcast at any later time, so a party that gives up on an open should spend its funding input elsewhere.

Step 3 before step 5 is the reason the trigger floats. A pre-signed trigger transaction would commit to the funding txid, which a co-funder controls until publication. Rerolling their input signature would strand the exit. A datasig commits to no outpoint and survives.

### Activation

Either party, or anyone holding the datasigs, broadcasts `Trigger`, producing a `Ledger` output at counter 0. The attacker pays one fee and both wait `delay` blocks. This is the channel's griefing vector, not theft.

### Update

Both parties exchange datasigs over $(\textsf{TAG\_UPDATE} \Vert \text{category} \Vert c_{next} \Vert d_{next})$. The contract builds the message itself, so cross-channel replay is structurally impossible.

The predecessor is deliberately absent from the message. That is what lets a later update bind onto *any* earlier state output, skipping intermediates. Each instance reads only its own `activeInputIndex`, so many channels update in one transaction, and appended inputs and outputs pay the fee.

Two ordering rules. On the receiving side, never treat $c_{next}$ as current until its settlement shape and both datasigs are held; retain the last fully signed state until then. On the sending side, releasing your own datasig for $c_{next}$ lets the counterparty complete and publish it at any time, so count it as possible until a higher state is fully signed.

### Settlement

After `delay` blocks, anyone holding the shape and whatever it asks for broadcasts `Settle` with arguments $m$, $n$ and optional padding:

- the ledger at the input index its shape pins (input 0 for a single channel);
- its burn at output $i$;
- the payouts;
- then at most one tokenless fee input and one tokenless change output.

If the fee is taken from the pot, the transaction *can* collapse to $\text{inputs} = m$, $\text{outputs} = n$ — but it may also carry one more output, and whoever settles takes what the shape leaves unpaid through it. An agreed fee lets anyone settle without bringing a coin; it does not set the fee the miner sees. The contract re-serialises inputs $\[0..m)$ and outputs $\[0..n)$ and compares the hash against $d$. The shape is the transaction's own inputs and outputs, not a push.

The serialisation is fixed-width and deliberately not Bitcoin-compatible: 9-byte value and token amount, 4-byte length prefixes on variable fields, no CompactSize, no token bitfield. Neither this format nor a consensus-compatible one can tell a fungible-only output from one that also carries an empty-commitment immutable NFT, because introspection returns identical fields for both. That is harmless in a BCH-only pot.

Because nothing signs a `Settle` input's unlocking script, anyone may swap the padding of a broadcast settlement, changing its txid while leaving its outputs intact. Nothing pre-signed chains onto a settlement, so this is harmless.

### Theft Response

An attacker broadcasting a stale update $i$ creates a state output and starts its clock. The victim binds the latest update onto that output, whether or not it has confirmed. BCH has had no unconfirmed-chain limit since 2021[\[20\]](https://github.com/softwareverde/bitcoin-cash-chips/blob/master/unconfirmed-transaction-chain-limit.md), and this response double-spends the stale `Settle_i` before it becomes valid. Double-spending the stale update itself from its parent would not work: nodes reject a transaction that conflicts with one already in their mempool.

The response window is `delay − 1` blocks: a stale output settled at age `delay` leaves `delay − 1` blocks to answer, so `delay = 1` gives none. Extraction then takes a further `delay`.

Reaction is uniform. A watchtower needs the latest update tuple (counter, digest and two datasigs, 164 bytes) and no key. It pays the fee from its own coin.

### Close

`Close` signs the real transaction. Signers must generate and accept only `SIGHASH_ALL | SIGHASH_UTXOS`: `checkSig` accepts any flag, and a `SIGHASH_SINGLE` signature would commit only to the output at its own index — the zero-value burn — leaving the payouts open.

The signature commits to the outpoint, so an *on-chain* update voids it. Off-chain updates do not move the outpoint, though, and an untriggered channel sits on one `Setup` output for its whole life. A released `Close` signature stays valid until that outpoint is spent, so signers must not sign further updates in the meantime. To abandon a pending close, move the outpoint with `Trigger`, or with an `Update` once triggered.

A `Close` can share a transaction with another channel's `Settle` in two cases: when the `Close` spends a coin without a token (an airdrop sweep), and when the settled state covers the closed channel's coin and burn. In the second case the settled shape's payouts stand in for the closed channel's — so a signer must account for every input of the transaction it signs, not only its own balance among the outputs.

`Close` has no identity check, which makes it the only path able to sweep BCH airdropped to the contract address. On a tokenless input the burn requirement simply does not apply.

## HTLCs

The channel knows nothing of hashlocks. A multi-hop payment is a settlement shape containing terminal HTLC outputs[\[17\]](https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949):

```
OP_IF
    OP_SHA256 <H> OP_EQUALVERIFY <recipient> OP_CHECKSIG
OP_ELSE
    <cltv> OP_CHECKLOCKTIMEVERIFY OP_DROP <sender> OP_CHECKSIG
OP_ENDIF
```

Adding or removing an HTLC is an ordinary update, because it changes the shape and therefore the digest. Off-chain resolution is novation: once the preimage is disclosed, both parties sign a state with the HTLC folded into the balances. No per-HTLC keys, revocation data or key disclosure are involved, and a stale state cannot resurrect a resolved HTLC.

HTLC expiry must exceed the worst-case close path plus `delay`. For multi-hop routing this compounds: each hop's timelock must absorb another `delay`, so routes are practical only with a small one.

## Extensions

These are sketched rather than implemented. None needs a different primitive.

- **More participants.** Every party's key goes into the message and every party's datasig is required. Reaction stays one uniform rebind.
- **Multi-asset.** A UTXO holds one token category, so the pot splits into a `Ledger` holding all BCH plus one dust fragment per token. A fragment must recognise the channel's *termination*, not merely its presence: an `Update` carries the 33-byte mutable category on the ledger input too, so input-recognition would let anyone holding an update tuple release a fragment mid-channel. The mark only `Settle` and `Close` can produce is the burn — an output carrying the 33-byte category on a bare `OP_RETURN`. A fragment requires that output, taking its index as an argument so joint batches stay possible. The bounds give a fragment design two things: a fragment spent in a `Settle` is necessarily a covered input, and its tokens go where the shape says or are destroyed — so "no token output beyond what the covered fragments bring" is checkable from the preimage, with the second half that every token a fragment brings needs a pinned output or it is lost. What is still missing: an input record holds value and category, which identifies a ledger but not a fragment, since anyone can hold that category's tokens and a fragment brings an *amount* the record omits. A fragment design needs the covered inputs' locking bytecode and token amount. The genesis precondition matters more here: a party holding a minting NFT of the category could produce the burn at will, which the co-signed genesis excludes.
- **Refresh and splicing.** A refresh function would have to omit the template check and validate the new script another way. If it resets the counter, the message must carry an epoch so datasigs cannot replay across incarnations.
- **Self-financing watchtowers** via a bounty output in the rebind.

## Validation

Validation runs were performed by mainnet_pat using Claude Fable, against libauth's `BCH_2026_05` VM and Bitcoin Cash Node 29.0.0 in regtest under standard relay policy, with a separate implementation of the settlement hash. Every passing `Settle` is a byte-for-byte agreement between the two. The runs confirmed:

- The trigger datasigs survived a re-rolled funding txid.
- One update tuple bound onto states 0, 3, 7 and 8.
- A keyless watchtower answered a stale state.
- Batched updates worked; a joint batch settles only when each state covers both ledgers and both burns.
- The transaction-shape bounds accept exactly the transactions the rule allows (a search over 1,513 candidates), on both networks.
- Every row of the security table held, with the signer-rule qualifications noted there.
- The co-signed genesis procedure refuses altered outputs, and a re-rolled funding signature changes only the txid.

Revision 3.1's removal of the two implied checks changed no verdict on that search, nor on a second one over 2,218 candidates claiming a count at or below the ledger's index; with the checks put back, the listing compiles to revision 3's code byte for byte. The capacity figures in Limitations were measured on the 306-byte build, on both networks.

## Security Analysis

| Vector | Bound |
|---|---|
| Redirect the pot | digest over the input and output prefixes |
| Co-spend one output list across settlements | contract pins input position and burn (implied by the bounds); all token-bearing inputs and outputs covered |
| Under-paying batch | every channel covers every pot; the signer's balance check rejects a short total (a short *share* needs the fallback rule) |
| Reduce the pot | signer's balance check from committed input values; the judgment of which inputs are pots stays with the signer |
| Steal via stale state | rebind within `delay − 1` |
| NFT survives settlement | single descendant, pinned mutable to `OP_RETURN` at the spending index |
| Swap the settlement shape | digest; `m` and `n` are inside the preimage |
| Swap the channel | category in contract-built messages and in the burn |
| Replay a trigger as an update | disjoint tags; $0 > 0$ is false |
| Smuggle the NFT on update | category pinned on the output; single descendant |
| Counter overflow | `toPaddedBytes` aborts at $2^{31}$ |
| Unsettleable shape | signer VM-evaluates `Settle` (passes ≠ buildable); padding buys operation cost up to the 10,000-byte preimage ceiling |
| No dispute window | $1 \le$ `delay` $\le 65535$; effective window `delay − 1` |
| Stale `Close` | no update after releasing a `Close` signature |
| `Close` flag abuse | signer accepts only `SIGHASH_ALL \| SIGHASH_UTXOS` |
| Funding hostage | trigger datasigs exchanged before funding signatures are released |
| Funding over-spend | signer spends only coins it agreed to, and receives its own change in full |

The contract's bounds imply $m > i$ and $n > i$. A shape with $n = i + 1$ pins the burn but no payout, handing the pot to whoever settles; signers set $n$ to the shape's full output count, at least $i + 2$ — a payout at index $n$ or beyond falls outside the hash, and the balance check is the guard against a short shape. The balance, the exclusion of foreign burns outside a deliberate batch, the ledgers-only input prefix, and the per-party shares remain signer rules.

The design converts a punitive deterrent into a liveness obligation. Breaching costs one fee and gains nothing when answered, so griefing is cheap and unpunished. A watchtower that goes dark for `delay` costs the balance.

## Limitations

- **`delay` is a statute of limitations.** After it expires, a confirmed stale settlement is final.
- **Batched settlement needs jointly signed shapes**, each covering the others' burns and pots, all signed in one session. A session that stops halfway, or one channel settling alone, can strand the other until both sign something newer; signers pre-sign an ordinary fallback state at counter $c+1$ before any joint state at $c$. The joint state at $c$ is signed *below* the fallback's counter, which is safe only because its balances equal the fallback's. A watchtower answers an older state with the newest tuple it holds — the fallback — so a batch settles only while every party and every tower lets counter $c$ stand. Unilateral settles are one channel per transaction at input 0; `Close` remains the interactive joint exit.
- **Settle capacity.** `Settle` rebuilds the preimage within an operation-cost budget of $(41 + \text{unlocking length}) \times 800$, and the preimage is one stack item capped at 10,000 bytes. The preimage is 46 bytes of header, plus per covered input $9 + 4 + \text{category length}$, plus per covered output $30 + \text{category} + \text{commitment} + \text{script lengths}$ (a burn is 64 bytes, a P2PKH payout 55, a P2SH32 payout 65). The padded ceiling is **178 P2PKH or 151 P2SH32 payouts** behind the burn (176 / 149 in a batch of two), fixed by the 10,000-byte limit. Without padding the limit is the operation-cost budget: **burn + 35 P2PKH or 34 P2SH32 payouts**, and both burns + 34 or 33 in a batch of two. That line sits close to the budget and moves with the redeem script's size: with a `delay` of 128 or more, one channel pins 36 P2PKH payouts. A signer relies on the VM evaluation Appendix C asks for, not on these figures. Beyond 1,650 unlocking bytes, padding relies on the 2026 standardness change.
- **Envelope risk.** Two independent implementations of the settlement hash must agree byte-for-byte, input prefix included. A divergence bricks the channel at settle time. A diff harness is mandatory.
- **Variable `m`, `n` depend on loops.** Without them the counts are fixed and the checks unrolled. The protocol is unchanged.
- **Interactivity at open**, as with any shared 2-of-2 funding.

## Conclusion

The eltoo update layer is implementable on BCH today, with no consensus change. `SIGHASH_ANYPREVOUT` is replaced by `OP_CHECKDATASIG` over a contract-built message plus introspection over the spending transaction, and state is held in a mutable CashToken rather than in the script.

The result is simpler than Lightning: one stored tuple instead of per-state data, a uniform reaction, an $O(1)$ non-toxic watchtower payload, fees appended at broadcast, and no secret whose leak costs funds. It is not free. Punishment becomes liveness, settlement must be pre-agreed, and griefing is cheap.

Where BTC still waits on a signature flag, BCH has had the primitive by composition since 2018[\[21\]](https://gist.github.com/markblundeberg/79db7714c38bbba114dc192324f8382b); this work makes it a compact, validated construction.

## Appendix A — `Setup`

Written in CashScript[\[18\]](https://cashscript.org/docs/language/contracts). The appendices are the canonical source; compile them with `cashc` and your artifact's ABI is authoritative for push order. Unlocking data is pushed in reverse declaration order, followed by the function selector. `Trigger`: `<sigB> <sigA> <0>`. `Close`: `<sigB> <sigA> <1>`.

```solidity
pragma cashscript ^0.14.0;

bytes constant TAG_TRIGGER = 0x03;
bytes4 constant INITIAL_COUNTER = 0x00000000;

// Precondition: genesis created exactly one mutable NFT of the category and
// no fungibles. Its only possible descendant is pinned here, so no survivor.
function verifyStateTermination(bytes tokenCategory) {
    if (tx.inputs[this.activeInputIndex].tokenCategory == tokenCategory) {
        require(tx.outputs[this.activeInputIndex].tokenCategory == tokenCategory,
                "Close: channel NFT not terminated.");
        require(tx.outputs[this.activeInputIndex].lockingBytecode == 0x6a, // OP_RETURN
                "Close: channel NFT not terminated.");
        require(tx.outputs[this.activeInputIndex].value == 0,
                "Close: channel NFT not terminated.");
    }
}

contract Setup(
    bytes33 ledgerTokenCategory,    // 33 bytes, mutable capability appended
    bytes ledgerLockingBytecode,    // the Ledger's locking bytecode
    bytes32 initialDigest,          // settlement digest of state 0
    pubkey pubkeyA,
    pubkey pubkeyB
) {
    function Trigger(datasig sigA, datasig sigB) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Trigger: identity mismatch, use Close to recover");

        // target state is fixed at construction: one clock origin
        require(tx.outputs[this.activeInputIndex].lockingBytecode ==
                ledgerLockingBytecode, "Trigger: must become a ledger output");
        require(tx.outputs[this.activeInputIndex].tokenCategory ==
                ledgerTokenCategory, "Trigger: nft not carried");
        require(tx.outputs[this.activeInputIndex].nftCommitment ==
                INITIAL_COUNTER + initialDigest, "Trigger: wrong state");
        require(tx.outputs[this.activeInputIndex].value ==
                tx.inputs[this.activeInputIndex].value, "Trigger: value must not move");

        // outpoint-free: exchanged before funding, survives a re-rolled funding txid
        bytes message = TAG_TRIGGER + ledgerTokenCategory + initialDigest;
        require(checkDataSig(sigA, message, pubkeyA), "Trigger: bad signature A");
        require(checkDataSig(sigB, message, pubkeyB), "Trigger: bad signature B");
    }

    function Close(sig sigA, sig sigB) {
        // No identity check: also sweeps airdrops sent to the contract address.
        verifyStateTermination(ledgerTokenCategory);

        require(checkSig(sigA, pubkeyA), "Close: bad signature A");
        require(checkSig(sigB, pubkeyB), "Close: bad signature B");
    }
}
```

## Appendix B — `Ledger`

Unlocking data, as for Appendix A. `Update`: `<sigB> <sigA> <nextDigest> <nextCounter> <0>`. `Settle`: `<n> <m> <padding> <1>`. `Close`: `<sigB> <sigA> <2>`.

```solidity
pragma cashscript ^0.14.0;

bytes constant TAG_UPDATE = 0x01;
bytes constant TAG_SETTLE = 0x02;

// Precondition: genesis created exactly one mutable NFT of the category and
// no fungibles. Its only possible descendant is pinned here, so no survivor.
function verifyStateTermination(bytes tokenCategory) {
    if (tx.inputs[this.activeInputIndex].tokenCategory == tokenCategory) {
        require(tx.outputs[this.activeInputIndex].tokenCategory == tokenCategory,
                "Close or Settle: channel NFT not terminated.");
        require(tx.outputs[this.activeInputIndex].lockingBytecode == 0x6a, // OP_RETURN
                "Close or Settle: channel NFT not terminated.");
        require(tx.outputs[this.activeInputIndex].value == 0,
                "Close or Settle: channel NFT not terminated.");
    }
}

function parseStateCommitment(bytes stateCommitment) returns (int, bytes32) {
    bytes counter, bytes digest = stateCommitment.split(4);
    return int(counter), unsafe_bytes32(digest);
}

// Rebuilds a preimage over the consumed input prefix [0..m) and the produced
// output prefix [0..n). The bounds in Settle imply m > i and n > i (this
// ledger's input and its burn carry tokens, so neither can be the tokenless
// uncovered slot): the input position is pinned in the contract, and the
// signer can balance the shape from the preimage alone:
//   sum(outputs[0..n)) == sum(input values[0..m)) - agreed pot-fee.
// Every token-bearing input and output is covered, so in a batch each
// signer's check sees every pot.
function settlementHash(bytes ledgerTokenCategory, int counter, int m, int n) returns (bytes32) {
    bytes pre = TAG_SETTLE + ledgerTokenCategory
              + toPaddedBytes(counter, 4) + toPaddedBytes(m, 4) + toPaddedBytes(n, 4);

    // input prefix: value + category; the category identifies the channel and
    // its script, so committing the script would add bytes for no gain
    for (int j = 0; j < m; j++) {
        pre = pre + (toPaddedBytes(tx.inputs[j].value, 9)
                  + toPaddedBytes(tx.inputs[j].tokenCategory.length, 4) + tx.inputs[j].tokenCategory);
    }

    for (int k = 0; k < n; k++) {
        pre = pre + (toPaddedBytes(tx.outputs[k].value, 9)
                  + toPaddedBytes(tx.outputs[k].tokenCategory.length, 4) + tx.outputs[k].tokenCategory
                  + toPaddedBytes(tx.outputs[k].nftCommitment.length, 4) + tx.outputs[k].nftCommitment
                  + toPaddedBytes(tx.outputs[k].tokenAmount, 9)
                  + toPaddedBytes(tx.outputs[k].lockingBytecode.length, 4) + tx.outputs[k].lockingBytecode);
    }
    return sha256(pre);
}

contract Ledger(
    bytes33 ledgerTokenCategory, // 33 bytes, mutable capability appended
    int delay,                   // raw OP_CSV operand: 1..65535 blocks
    pubkey pubkeyA,
    pubkey pubkeyB
) {
    function Update(
        int nextCounter,         // signer: refuse < 1 or > 2147483647
        bytes32 nextDigest,
        datasig sigA,
        datasig sigB
    ) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Update: identity mismatch, use Close to recover");

        int counter, bytes32 unused digest =
            parseStateCommitment(tx.inputs[this.activeInputIndex].nftCommitment);
        require(nextCounter > counter, "Update: commitment must advance");

        bytes4 nextCounterSerialized = toPaddedBytes(nextCounter, 4);
        require(tx.outputs[this.activeInputIndex].nftCommitment ==
                nextCounterSerialized + nextDigest, "Update: commitment mismatch");

        require(tx.outputs[this.activeInputIndex].lockingBytecode ==
                tx.inputs[this.activeInputIndex].lockingBytecode, "Update: channel self-preservation");
        require(tx.outputs[this.activeInputIndex].tokenCategory ==
                tx.inputs[this.activeInputIndex].tokenCategory, "Update: channel self-preservation");
        require(tx.outputs[this.activeInputIndex].value ==
                tx.inputs[this.activeInputIndex].value, "Update: channel self-preservation");

        // predecessor absent on purpose: enables binding onto any earlier state
        bytes message = TAG_UPDATE + ledgerTokenCategory + nextCounterSerialized + nextDigest;
        require(checkDataSig(sigA, message, pubkeyA), "Update: bad signature A");
        require(checkDataSig(sigB, message, pubkeyB), "Update: bad signature B");
    }

    // padding buys operation-cost budget for large shapes
    function Settle(bytes unused padding, int m, int n) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Settle: identity mismatch, use Close to recover");

        // m > i and n > i are implied by the bounds below: this ledger's input
        // (identity check) and its burn (termination check) carry a token, so
        // neither can be the one tokenless uncovered slot. Do not remove the
        // identity, termination or tokenless checks without restoring these.
        console.log("Settle note: m and n must each be greater than this input's index");

        require(tx.inputs.length <= m + 1, "Settle: too many inputs");
        require(tx.outputs.length <= n + 1, "Settle: too many outputs");
        if (tx.inputs.length == m + 1) {
            require(tx.inputs[m].tokenCategory == 0x, "Settle: fee input must be tokenless");
        }
        if (tx.outputs.length == n + 1) {
            require(tx.outputs[n].tokenCategory == 0x, "Settle: change output must be tokenless");
        }

        verifyStateTermination(ledgerTokenCategory);

        int counter, bytes32 digest =
            parseStateCommitment(tx.inputs[this.activeInputIndex].nftCommitment);
        require(settlementHash(ledgerTokenCategory, counter, m, n) == digest,
                "Settle: shape does not match commitment");

        require(this.age >= delay, "Settle: grace period not expired");
    }

    function Close(sig sigA, sig sigB) {
        // No identity check: also sweeps airdrops sent to the contract address.
        verifyStateTermination(ledgerTokenCategory);

        require(checkSig(sigA, pubkeyA), "Close: bad signature A");
        require(checkSig(sigB, pubkeyB), "Close: bad signature B");
    }
}
```

## Appendix C — Off-Chain Obligations

These are things the contract cannot enforce. **Build each preimage yourself from the agreed balances, and sign only a digest you have computed. The rules below describe what you build; a state is not safe because it passes them.** A signer that instead validates a counterparty-proposed state against this list will accept states that cost it.

**Genesis**
- Follow Preparation's order: trigger datasigs exchanged and verified **before** any funding signature is released. Whoever holds your funding signature can broadcast later; if you abandon an open, spend your funding input elsewhere.
- Before signing the funding, check inputs and outputs: the category's `vout:0` coin is among the inputs, with at least one coin of your own and none you did not agree to spend; exactly one token output, the mutable NFT of the category, on the `Setup` address, holding **exactly** the pot state 0 commits; your own change is among the outputs, for the full amount due to you; no fungibles. A wallet that signs a counterparty-proposed funding must check the own-coins and change clauses; one that builds the funding itself enforces them by construction. The contracts never read the genesis commitment; `Trigger` writes the first 36-byte commitment.
- Sign your own inputs with `SIGHASH_ALL | SIGHASH_UTXOS`; treat the channel open when your own input is spent in a confirmed transaction — not by txid or by finding the token.
- $1 \le$ `delay` $\le 65535$, sized above the worst-case close path; the effective response window is `delay − 1`, so use at least 2. `delay` is a raw BIP68 operand: 0, 65536, bit 22 and bit 31 all remove or distort the window.

**Signer: counters and ordering**
- The first update has counter ≥ 1; counters strictly increase; never exceed 2147483647.
- Receiving: never treat $c_{next}$ as current until its shape and both datasigs are held; retain the last fully signed state until then. Sending: releasing your datasig for $c_{next}$ lets the counterparty publish it, so count it possible until a higher state is fully signed.

**Signer: settlement shape**
- Choose $m, n$ with $m > i$, $n > i$ (contract-implied); set $n$ to the number of outputs in the shape, at least $i + 2$. A payout at index $n$ or beyond falls outside the hash — the balance check is what catches a short shape. Single-channel settles place the ledger at input 0. The contract bounds the transaction to at most one tokenless fee input and one tokenless change output beyond the prefixes.
- **The input prefix holds ledgers only**: $m = 1$ for a single channel; in a batch, exactly the batch's ledgers, each recognised by its 33-byte category and its pot. A plain coin inside the prefix inflates both sides of the balance: whoever settles has to bring a coin of exactly that value, and the shape pays it out.
- The burn sits at output $i$: mutable, `OP_RETURN`, zero value, empty commitment.
- Balance: $\sum \text{outputs}\[0..n) = \sum \text{input values}\[0..m) - \text{agreed pot-fee}$.
- **A joint shape pays each party the sum of what the fallback states pay it**, less its share of any agreed fee. Totals balancing is not enough; shares must match.
- **No token output other than the burns of the covered ledgers.** A pinned token makes the state settleable by nobody, or, if the settlement itself creates its category, only by the holder of the coin that creates it.
- No other channel's burn unless co-signing a joint batch whose every shape you sign in the same session.
- Before signing joint states at counter $c$, fully sign an ordinary fallback state at $c+1$ for each channel with the same balances.
- The settlement is a standard transaction: no output below dust, only standard output scripts, and `OP_RETURN` scripts of at most 222 bytes in total beside the burn (the limit is on locking bytecode, opcodes included; each further burn in a batch costs one more byte).
- Payout scripts are used by no other channel or contract the counterparty could co-spend — including contracts that release a tokenless coin on seeing your payout, which could take the fee slot.
- `Settle` passes a local VM evaluation, with padding if needed; the preimage must be at most 10,000 bytes. A passing script is not a buildable transaction — check you can supply every covered input and pinned token.

**Signer: close**
- Generate and accept `Close` signatures only with `SIGHASH_ALL | SIGHASH_UTXOS`.
- After releasing a `Close` signature for an outpoint, sign no update until that outpoint is spent.
- A `Close` transaction spends the channel being closed and nothing else of yours, unless you have accounted for every input.

**HTLCs**
- Expiry exceeds the worst-case close path plus `delay`.

**Persistence**
- Retain the settlement shape, input prefix included, not only its digest.

**Parity**
- The off-chain settlement hash must be byte-identical to `settlementHash`, input prefix included. Diff the preimage hex from both before mainnet.

**Builder**
- Select UTXOs by token, not by address.
- Place the ledger at the input index its shape pins. The fee comes from one coin, without a token, as the single uncovered input; change is the single uncovered output. A wallet with several small coins, or its satoshis on token outputs, must consolidate first.
- Use transaction version 2 and sequence `delay` on the `Settle` input.
- Tokenless UTXOs are `Close`-only.

## Revisions

**Revision 3.2**
- Prior art credited: Lundeberg's 2019 `CHECKDATASIG`-covenant emulation of
  `SIGHASH_NOINPUT`[21], which named eltoo as its application. The abstract and
  conclusion now claim a compact, validated construction of a capability known
  since 2018, not the capability itself. Dependencies notes the preimage-
  revelation substitute for introspection and what it could not do (other
  inputs' prevout values, which batch coverage relies on). Contracts unchanged.
- Corrections to the new text: P2SH20 collision resistance stated as ~80 bits
  (birthday bound), and the funding change clause now requires the full amount due.

**Revision 3.1**
- Contract: removed the explicit `m > i` / `n > i` checks (306 bytes) — implied
  by the transaction bounds, since the ledger's input and its burn carry tokens
  and cannot occupy the tokenless uncovered slot.
- Procedure: Preparation reordered so trigger datasigs are held before any
  funding signature is released (a funding signature given first is a hostage);
  the funding checklist now covers the inputs — including that a party spends
  only coins it agreed to and receives its own change.
- Wording edits; capacity figures measured on the 306-byte build.

**Revision 3**
- Contract: the settling transaction is bounded to at most one uncovered input
  and one uncovered output, both tokenless — every token-bearing input and
  output falls under the digest, and every channel of a batch sees every pot.
  Digest format unchanged.
- Procedure: signers build preimages rather than validate proposed ones;
  ledgers-only input prefix; per-party shares checked against the fallback
  states; no token output other than the burns; co-signed genesis procedure
  written down; the funding must hold exactly the pot, which is inside every
  digest.
- Wording edits.

**Revision 2**
- Contract: the settlement digest also commits the consumed input prefix
  (value and category), with signer-chosen `m`, `n` — pins the input position
  and makes the balance check self-contained, and breaks the format so a
  revision-1 signer cannot produce co-spendable states. Category typed
  `bytes33`.
- Procedure: `Close` restricted to `SIGHASH_ALL | SIGHASH_UTXOS`; joint batches
  require pre-signed fallbacks.
- Wording edits.

**Revision 1**
- Contract: `Settle` and `Close` burn the NFT explicitly to `OP_RETURN` at the
  spending index — no survivor, including an immutable downgrade; settle loop
  rewritten and a padding argument added for operation-cost headroom.
- Procedure: Appendix C extended — `delay` range, counter bounds, stale-`Close`
  rule, dust and VM-evaluation checks.
- Wording edits (HTLC operand order, theft response, dependencies).

## License

[MIT No Attribution](https://opensource.org/license/mit-0/).

## Acknowledgments

The update layer is Decker, Russell & Osuntokun's[\[3\]](https://blockstream.com/eltoo.pdf). The outpoint-free authorisation pattern is Lundeberg's 2019 `CHECKDATASIG`-covenant emulation of `SIGHASH_NOINPUT`[\[21\]](https://gist.github.com/markblundeberg/79db7714c38bbba114dc192324f8382b), which named eltoo as its application; the BCH/Monero swaplock carried the idea into native introspection, using adaptor signatures[\[19\]](https://raw.githubusercontent.com/LLFourn/one-time-VES/master/main.pdf) where this construction uses plain data signatures. Thanks to the CashScript maintainers for user-defined functions, and to the CashTokens authors for the commitment field the state lives in.

## References

1. Poon, J., Dryja, T.: The Bitcoin Lightning Network: Scalable Off-Chain Instant Payments (2016), https://lightning.network/lightning-network-paper.pdf
2. Decker, C., Wattenhofer, R.: A Fast and Scalable Payment Network with Bitcoin Duplex Micropayment Channels (2015), https://tik-old.ee.ethz.ch/file/716b955c130e6c703fac336ea17b1670/duplex-micropayment-channels.pdf
3. Decker, C., Russell, R., Osuntokun, O.: eltoo: A Simple Layer2 Protocol for Bitcoin (2018), https://blockstream.com/eltoo.pdf
4. BIP-118: SIGHASH_ANYPREVOUT for Taproot Scripts, https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki
5. HF-20180820: OP_CHECKDATASIG and OP_CHECKDATASIGVERIFY Specification, https://documentation.cash/protocol/forks/op_checkdatasig.html
6. CHIP-2021-02: Native Introspection Opcodes, https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md
7. CHIP-2022-02: CashTokens, https://cashtokens.org/docs/spec/chip
8. CHIP-2021-05: Targeted Virtual Machine Limits, https://github.com/bitjson/bch-vm-limits/
9. CHIP-2024-07: High-Precision Arithmetic for Bitcoin Cash, https://github.com/bitjson/bch-bigint/
10. CHIP-2021-03: Bigger Script Integers, https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Bigger-Script-Integers.md
11. CHIP-2021-05: Bounded Looping Operations, https://github.com/bitjson/bch-loops
12. CHIP-2025-05: Function Definition and Invocation Operations, https://github.com/bitjson/bch-functions
13. CHIP-2025-05: Re-Enable Bitwise Operations, https://github.com/bitjson/bch-bitwise
14. CHIP-2024-12: Pay to Script, https://github.com/bitjson/bch-p2s
15. BIP-68: Relative lock-time using consensus-enforced sequence numbers, https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki
16. BIP-112: CHECKSEQUENCEVERIFY, https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki
17. TierNolan: Re: Alt chains and atomic transfers, https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949
18. CashScript language reference, https://cashscript.org/docs/language/contracts
19. Fournier, L.: One-Time Verifiably Encrypted Signatures A.K.A. Adaptor Signatures, https://raw.githubusercontent.com/LLFourn/one-time-VES/master/main.pdf
20. CHIP: Unconfirmed Transaction Chain Limit, Software Verde (Josh Green et al.), https://github.com/softwareverde/bitcoin-cash-chips/blob/master/unconfirmed-transaction-chain-limit.md
21. Lundeberg, M.B.: BCH floating transactions: SIGHASH_NOINPUT emulation using CHECKDATASIG covenants (2019), https://gist.github.com/markblundeberg/79db7714c38bbba114dc192324f8382b

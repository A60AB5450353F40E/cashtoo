# Cashtoo: Eltoo Channels on Bitcoin Cash

    Author: bitcoincashautist
    Last Edit Date: 2026-11-27

**Abstract.** The Lightning Network (LN) invalidates superseded channel states by punishment: the party who broadcasts a stale state forfeits the channel balance. This requires asymmetric, per-state "toxic" data, forbids channel extension beyond two participants, and forces fee estimation at signing time. The simpler construction, eltoo, replaces punishment with supersession — any later state may respend any earlier one — but it has remained undeployed on Bitcoin (BTC) because it requires `SIGHASH_ANYPREVOUT`, which is still unactivated.

In this work, we present an equivalent capability on Bitcoin Cash (BCH) without any sighash change. An *outpoint-free authorisation* is obtained by combining `OP_CHECKDATASIG` over a contract-constructed message with native introspection over the spending transaction, giving floating transactions by composition rather than by a new signature flag. Channel state is held in a mutable CashToken NFT, which makes the channel address stable, the state unforgeable, and the watchtower payload a single non-toxic tuple of constant size.

The resulting construction is simpler to implement than LN, permits extension beyond two participants, removes fee estimation from the signing path, and requires no consensus change.

**Keywords:** Blockchain · Payment Channels · Layer 2 · Eltoo · CashTokens · Introspection · Bitcoin Cash.

## Introduction

The name is a portmanteau of Bitcoin *Cash* and *eltoo*.

Layer 2 protocols are built on one primitive: the ability to make an old state unenforceable. Bitcoin's original `nSequence` replacement was never consensus-enforced, so every deployed protocol solves it differently. The Lightning Network[\[1\]](https://lightning.network/lightning-network-paper.pdf) solves it with punishment: each channel state carries a revocation key for the state before it, and publishing an old state forfeits everything. Decker & Wattenhofer[\[2\]](https://tik-old.ee.ethz.ch/file/716b955c130e6c703fac336ea17b1670/duplex-micropayment-channels.pdf) solve it, in reverse, with decrementing timelocks in an invalidation tree.

Both are workable and both are awkward. Punishment introduces *toxic information*: each party stores data per state that must not leak, and must respond differently depending on which specific state the counterparty broadcast. That asymmetry is also what limits LN to two participants, since reacting to a misbehaving peer is combinatorial in a larger group.

eltoo[\[3\]](https://blockstream.com/eltoo.pdf) removes the asymmetry. No state is punished; every state is simply superseded by any later one. Both parties hold identical data, only ever the latest tuple, and no secret exists whose leak costs funds. The paper observes that the protocol extends to $N$ participants by listing more keys, that reaction is uniform regardless of which state is attacked, and that fees can be added at broadcast time rather than estimated at signing time.

It also observes what it needs: transactions that can bind to any previous output with a matching script, i.e. `SIGHASH_NOINPUT`, later folded into `SIGHASH_ANYPREVOUT`[\[4\]](https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki). Eight years after the eltoo paper, APO remains unactivated, and eltoo remains a specification.

BCH has taken the other path. It declined SegWit and solved malleability by deploying capabilities instead: `OP_CHECKDATASIG`[\[5\]](https://documentation.cash/protocol/forks/op_checkdatasig.html) in 2018, native introspection[\[6\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md) in 2022, CashTokens[\[7\]](https://cashtokens.org/docs/spec/chip) in 2023, then targeted VM limits[\[8\]](https://github.com/bitjson/bch-vm-limits/), 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) and the end of script standardness rules[\[10\]](https://upgradespecs.bitcoincashnode.org/) in 2025, followed by bounded loops[\[11\]](https://github.com/bitjson/bch-loops), functions[\[12\]](https://github.com/bitjson/bch-functions), bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) and the P2S output type[\[14\]](https://github.com/bitjson/bch-p2s) in 2026.

Checkdatasig, native introspection and CashTokens are what make this work possible. Checkdatasig lets signers authorise a Script-built shape. Introspection lets the spending contract verify the *shape* of the transaction that spends it. CashTokens provide an unforgeable per-channel identifier, created at genesis, and a commitment holding channel state on a UTXO whose address never changes. Together they let a signature authorise a **state** rather than a transaction, which is exactly what `SIGHASH_NOINPUT` was for.

In this work we present a payment channel construction on BCH with the properties of eltoo and none of its consensus dependencies.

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

Introspection does not help LN port, because revoking a commitment is not a matter of constraining a transaction's shape — it is a matter of holding a key the counterparty must avoid. The only thing a BCH port gains is lower fees for second-stage transactions, which large blocks had already lowered anyway.

Conversely, the mechanism that makes this construction possible is not a workaround for malleability. It is the primitive APO provides, obtained by composition:

- **Authorisation is outpoint-free** because a datasig signs a message the contract rebuilds, and introspection checks the transaction against that message. The signature never sees an outpoint.
- **State survives settlement-and-return** because it lives in an NFT, not in a script, so the address is constant and the covenant needs only to compare a locking bytecode to itself.

The construction is therefore a faithful implementation of eltoo's *update layer*, with the signature-flag dependency replaced by introspection plus a state token.

## Dependencies

CHIPs are identified by the year and month in which drafting began, so identifiers are not unique across a month; `CHIP-2021-05`[\[8\]](https://github.com/bitjson/bch-vm-limits/)[\[11\]](https://github.com/bitjson/bch-loops) and `CHIP-2025-05`[\[12\]](https://github.com/bitjson/bch-functions)[\[13\]](https://github.com/bitjson/bch-bitwise) each name two unrelated proposals.

Required by the protocol, all active:

| Capability | Since | Role |
|---|---|---|
| `OP_CHECKDATASIG`[\[5\]](https://documentation.cash/protocol/forks/op_checkdatasig.html) | 2018 | outpoint-free authorisation |
| Native introspection[\[6\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md) | 2022 | transaction-shape enforcement |
| Relative locktime, `OP_CSV`[\[15\]](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki)[\[16\]](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki) | 2016 | the settlement delay |
| 64-bit script numbers[\[8\]](https://github.com/bitjson/bch-vm-limits/) | 2025 | satoshi and token amounts in the settlement hash |
| CashTokens mutable NFT[\[7\]](https://cashtokens.org/docs/spec/chip) | 2023 | channel identity, state, fixed address |

The settlement hash pads satoshi and token amounts to 9 bytes, so arithmetic above the 4-byte script-number range is required; `tokenAmount` is introspected as a 64-bit integer regardless.

CashTokens are the one entry with a substitute: placing state in the script instead (a simulated-state covenant that advances its own script hash each update) removes the dependency, at the cost of a moving address, per-state script matching, and a watchtower payload that grows $O(n)$ again. The NFT is what makes the address stable and the tuple non-toxic, so the rest of this paper assumes it.

Used by this implementation, activated 2025–2026, required by none of the protocol:

| Capability | Since | Why used | Cost of omitting |
|---|---|---|---|
| Standardness removal[\[10\]](https://upgradespecs.bitcoincashnode.org/) | 2025 | large redeem scripts and witnesses relay | direct-to-miner submission |
| Bounded loops[\[11\]](https://github.com/bitjson/bch-loops) | 2026 | verify a variable number of outputs | fixed `n`, unrolled checks |
| Functions[\[12\]](https://github.com/bitjson/bch-functions) | 2026 | share the termination check | duplicated bodies, larger artifacts |
| P2S output type[\[14\]](https://github.com/bitjson/bch-p2s) | 2026 | nothing | nothing |
| Bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) | 2026 | nothing | nothing |
| 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) | 2025 | nothing | nothing, 64-bit suffices |

P2S is not used at all: the covenant never reads a redeem script, it only compares bytecodes to each other or to a constant, so the address type is irrelevant to correctness. P2SH32 is chosen for collision resistance and compactness.

## The Channel Primitive

Two contracts, both P2SH32 — a choice for compactness and collision resistance, not a requirement: `Setup` takes the `Ledger` bytecode as an untyped `bytes`, so a P2SH20 target works unchanged. P2S is out of reach at these sizes, both contracts exceeding its 201-byte locking-bytecode cap.

**`Setup`** holds the funded pot. It has a `Close` branch, requiring both parties' signatures over the real transaction, and a `Trigger` branch, requiring two datasigs over *the state-0 commitment fixed at construction*. The trigger exists only to defer the settlement timelock: were the funding output to carry the settlement branch directly, the relative timelock would begin at funding confirmation and an idle channel would expire unless refreshed on chain. One hop of indirection means the clock starts only when a state is actually broadcast.

**`Ledger`** holds the pot after triggering. It has `Update`, `Settle` and `Close`. Its state is a 36-byte NFT commitment:

$$
\underbrace{c}_{\text{counter, }4} \;\Vert\; \underbrace{d}_{\text{settlement digest, }32}
$$

and the token category is the channel identifier. Because the category is unforgeable and is required on both the spent and created UTXO of an update, it authenticates the channel far more strongly than an address does — an address is trivially forgeable by airdrop.

Thirty-six bytes sits within the 40-byte commitment limit of the original CashTokens specification, so the later increase to 128 bytes is not a dependency either.

`Update` is a ratchet. It requires $c_{next} > c$, preserves the pot, the bytecode and the NFT, and rotates the commitment to $c_{next} \Vert d_{next}$. It moves no value.

`Settle` reads $c$ and $d$ from the spent commitment and requires that the transaction's first $n$ outputs hash to $d$ exactly. It is gated on `this.age >= delay`. It takes **no signature at all**: $d$ is a hash, so constructing a matching transaction requires already knowing the state, and the unforgeable NFT is what makes $d$ trustworthy. Settlement is therefore permissionless without being forgeable, and any third party holding the settled tuple can broadcast it.

`Close` requires both parties' signatures over the real transaction. Being interactive, it is the only path where a pot-funded fee needs no pre-agreement; on `Settle` the fee must be baked into the signed shape.

Every path burns the NFT. Since a mutable NFT carries no minting capability and genesis mints no fungibles of its category, the token supply is fixed at genesis and no fungible output of the category can ever exist. That is what lets the termination check be a single comparison of the 33-byte capability-appended form against every output.

## Transaction Flow

### Preparation

Parties agree the pot, the settlement delay and an initial split. In order:

1. Instantiate `Ledger`; its locking bytecode becomes a `Setup` constructor argument.
2. Instantiate `Setup`.
3. Exchange **trigger datasigs** and the **state-0 settlement preimage**, its digest, and its trailing change addresses. Nothing is funded.
4. Fund and confirm.

Step 3 before step 4 is the whole reason for the floating trigger. A pre-signed trigger transaction would commit to the funding transaction's txid, which a co-funder controls until publication; rerolling their input signature would strand the escape. A datasig commits to no outpoint and survives.

### Activation

Either party broadcasts `Trigger`, producing a `Ledger` output at counter 0. Anyone holding the tuple may do this, at a cost of one transaction fee, forcing a `delay`-block wait. It is the channel's griefing vector and is not theft.

### Update

Both parties exchange `Update` datasigs over $(\textsf{TAG\_UPDATE} \Vert \text{category} \Vert c_{next} \Vert d_{next})$. The message is built by the contract, not supplied, so replay across channels is structurally impossible rather than merely unlikely.

The predecessor is deliberately absent from the message. That is what allows a later update to be rebound onto *any* earlier state output, skipping intermediates.

Updates are cheap and composable: each contract instance reads only its own `activeInputIndex`, so many channels may be updated in one transaction, and any appended inputs and outputs are free for fee payment and change.

### Settlement

After `delay` blocks, either party — or any third party with the state — broadcasts `Settle` with the settlement preimage as witness. The contract re-serialises the first $n$ outputs and compares against $d$.

Serialisation is fixed-width and deliberately not Bitcoin-compatible: 9-byte value and token amount, 4-byte length prefixes on variable fields, no CompactSize and no token bitfield. Byte-compatibility with consensus serialisation would buy nothing and would import the empty-NFT ambiguity, since a contract cannot distinguish a fungible-only output from one carrying an initially empty immutable NFT.

### Theft Response

An attacker broadcasting a stale state $i$ creates a spendable output at $i$ and starts the clock. The victim has two responses, depending on whether the stale update has confirmed:

| Timing | Action | Double-spends |
|---|---|---|
| `Update_i` unconfirmed | rebind latest update to $i$'s parent | `Update_i` |
| `Update_i` confirmed | rebind latest update to the $i$ output | `Settle_i` |

The first is one transaction and kills the attack outright. The second costs a further `delay`. Exposure is `delay` to detect, then up to `delay` to extract; the second window is a property of the construction and must be priced into `delay`.

Reaction is uniform: one latest tuple, bindable to any ancestor, reusable against every possible attack. This is why the state is safe to publish to unlimited watchtowers, each of which needs $O(1)$ data and no secret.

### Close

Both parties sign the real transaction with `SIGHASH_ALL | SIGHASH_UTXOS`. The signature commits to the outpoint, so a close negotiated at state $i$ is voided by any later update and must be renegotiated; there is no staleness handling because none is needed.

`Close` has no identity check, which makes it the only path able to sweep BCH airdropped to the contract address. It stays valid only while the termination check is unconditional.

## HTLCs

The channel knows nothing of hashlocks. Every channel operation is asset-agnostic, so a multi-hop payment is a settlement shape containing terminal HTLC outputs[\[17\]](https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949):

```
OP_IF
    <H> OP_SHA256 OP_EQUALVERIFY <recipient> OP_CHECKSIG
OP_ELSE
    <cltv> OP_CHECKLOCKTIMEVERIFY OP_DROP <sender> OP_CHECKSIG
OP_ENDIF
```

Adding or removing an HTLC is an ordinary update, since it changes the settlement shape and therefore the digest both parties sign. Off-chain resolution is novation: on preimage disclosure both parties sign a state with the slot replaced by adjusted balances.

Unlike LN, no per-HTLC keys, revocation data or key disclosure are involved, and a stale state cannot resurrect a resolved HTLC — it is superseded like everything else.

The HTLC expiry must exceed the worst-case close path plus the settlement delay, or the refund branch becomes live the moment the output appears and the receiver can never claim.

## Extensions

Not implemented in the appendices; sketched here because none of the three needs a different primitive.

**More participants.** Key lists are concatenated into the signed message and every party's datasig is required, with `tx.inputs.length` pinned so a subset cannot be spent alone. Reaction stays one uniform rebind, which is the property LN loses first.

**Multi-asset.** A UTXO holds tokens of one category, so a channel trading two assets splits into a `Ledger` holding all BCH and one fragment per token. Fragments carry dust, hold no state, and read the ledger's counter, so coupling is $O(N)$ — each fragment checks the ledger at index 0, the ledger compares each fragment's bytecode. All fragments must be spent in the same `Settle` or `Close`, since a ledger settled alone would burn the NFT and strand them. Cost is a permanent dust floor per fragment plus all-or-nothing liveness.

**Refresh and splicing.** With no refresh function, closing retires the category and needs a fresh `vout:0` genesis. Adding one means omitting the template check, so it must validate the new script another way — both signatures plus a script hash in the commitment — and, if the counter resets, carrying an epoch in the message so datasigs cannot replay across incarnations.

Also unbuilt and worth having: a bounty output in the rebind so watchtowers are self-financing, and a `Settle`-side fee that is not baked into the shape.

## Security Analysis

| Vector | Bound |
|---|---|
| Redirect the pot | digest comparison; the covenant is total over the settlement prefix |
| Reduce the pot | output-prefix only; a shortfall lands on the settler's change, unflagged |
| Steal via stale state | response rebind within `delay` |
| Double-settle | termination check over every output |
| Swap the settlement shape | digest comparison; `n` is inside the preimage |
| Swap the channel | category inside contract-built messages |
| Replay a trigger as an update | disjoint tags, and $0 > 0$ is false |
| Smuggle the NFT | category required on the created UTXO of `Update` |
| Counter overflow | `toPaddedBytes` aborts at $2^{31}$, so the signed-byte range is unreachable |

Counter `0` with $n = 0$ commits to nothing and therefore hands the pot to whoever broadcasts. It is a legitimate discretionary sweep, but silent, and signers should not emit it.

The system converts a punitive deterrent into a liveness obligation. Breaching costs one fee and gains nothing when answered, so griefing is cheap and unpunished. A watchtower that goes dark during the `delay` window costs the balance. This is the price of symmetric state and $N$-party extension, and it is not removable by scripting.

## Limitations

- **`delay` is a statute of limitations.** After it expires, a confirmed stale settlement is final.
- **Settlement must be pre-agreed.** `Settle` hashes from output 0, so a batched settle needs one jointly-signed state; batching is natural for `Update` and `Close` only.
- **Envelope risk.** Two independent implementations of the settlement hash that must agree byte-for-byte. Divergence bricks the channel at settle time, after the delay is spent. A diff harness is mandatory, not optional.
- **Variable `n` depends on loops.** Without `CHIP-2021-05`[\[11\]](https://github.com/bitjson/bch-loops), `n` becomes a constructor argument and the output checks are unrolled, which also fixes the HTLC slot count and enlarges the covenant. The protocol is unchanged; only the artifact differs.
- **Interactivity at open.** Unavoidable, as with any shared 2-of-2 funding.

## Conclusion

We have shown that the eltoo update layer is implementable on BCH today, with no consensus change, by replacing `SIGHASH_ANYPREVOUT` with `OP_CHECKDATASIG` over a contract-built message and native introspection over the spending transaction, and by holding state in a mutable CashToken rather than in the script.

The construction is simpler than Lightning in every dimension that matters: one stored tuple instead of per-state data, uniform reaction instead of per-state remedies, $O(1)$ non-toxic watchtower payloads, fees appended at broadcast, and no secret whose leak costs funds. It also opens the door to more than two participants, which the uniform reaction makes tractable rather than combinatorial.

It is not free. Punishment becomes liveness, settlement must be pre-agreed, and griefing is cheap. The address stays fixed and the state unforgeable, but the clock remains the clock.

Where BTC still waits on a signature flag, BCH gets the primitive by composition.

## Appendix A — `Setup`

Written in CashScript[\[18\]](https://cashscript.org/docs/language/contracts).

### Unlocking Data — Trigger

```
<sigA> <sigB>
```

### Unlocking Data — Close

```
<sigA> <sigB>
```

### Locking Script

```solidity
pragma cashscript ^0.14.0;

bytes constant TAG_TRIGGER = 0x03;
bytes4 constant INITIAL_COUNTER = 0x00000000;

function verifyStateTermination(bytes ledgerTokenCategory) {
    for (int k = 0; k < tx.outputs.length; k++) {
        require(tx.outputs[k].tokenCategory != ledgerTokenCategory,
                "Close: channel NFT not terminated.");
    }
}

contract Setup(
    bytes ledgerTokenCategory,      // 33 bytes, mutable capability appended
    bytes ledgerLockingBytecode,    // 35 bytes, the Ledger's P2SH32 script
    bytes32 initialDigest,          // settlement digest of state 0
    pubkey pubkeyA,
    pubkey pubkeyB
) {
    function Trigger(datasig sigA, datasig sigB) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Trigger: identity mismatch, use Close to recover");

        // the target state is fixed at construction: this branch cannot jump
        // ahead, so every activation shares one clock origin
        require(tx.outputs[this.activeInputIndex].lockingBytecode ==
                ledgerLockingBytecode, "Trigger: must become a ledger output");
        require(tx.outputs[this.activeInputIndex].tokenCategory ==
                ledgerTokenCategory, "Trigger: nft not carried");
        require(tx.outputs[this.activeInputIndex].nftCommitment ==
                INITIAL_COUNTER + initialDigest, "Trigger: wrong state");
        require(tx.outputs[this.activeInputIndex].value ==
                tx.inputs[this.activeInputIndex].value, "Trigger: value must not move");

        // outpoint-free authorisation: exchanged before funding, so a re-rolled
        // funding signature cannot strand either party
        bytes message = TAG_TRIGGER + ledgerTokenCategory + initialDigest;
        require(checkDataSig(sigA, message, pubkeyA), "Trigger: bad signature A");
        require(checkDataSig(sigB, message, pubkeyB), "Trigger: bad signature B");
    }

    function Close(sig sigA, sig sigB) {
        // No identity check: this branch allows cleaning up airdrops sent to the
        // contract address. Stays valid only while the burn below is unconditional.

        verifyStateTermination(ledgerTokenCategory); // Channel NFT must be terminated

        require(checkSig(sigA, pubkeyA), "Close: bad signature A");
        require(checkSig(sigB, pubkeyB), "Close: bad signature B");
    }
}
```

## Appendix B — `Ledger`

### Unlocking Data — Update

```
<nextCounter> <nextDigest> <sigA> <sigB>
```

### Unlocking Data — Settle

```
<n> <preimage>
```

### Unlocking Data — Close

```
<sigA> <sigB>
```

### Locking Script

```solidity
pragma cashscript ^0.14.0;

bytes constant TAG_UPDATE = 0x01;
bytes constant TAG_SETTLE = 0x02;

function verifyStateTermination(bytes tokenCategory) {
    for (int k = 0; k < tx.outputs.length; k++) {
        require(tx.outputs[k].tokenCategory != tokenCategory,
                "Close or Settle: channel NFT not terminated.");
    }
}

function parseStateCommitment(bytes stateCommitment) returns (int, bytes32) {
    bytes counter, bytes digest = stateCommitment.split(4);
    return int(counter), unsafe_bytes32(digest);
}

// Notes:
// - n=0 commits to nothing, meaning anyone can sweep the balance
// - n < outputCount allows 3rd parties to pay in fees and take out change
function settlementHash(bytes ledgerTokenCategory, int counter, int n) returns (bytes32) {
    bytes pre = TAG_SETTLE + ledgerTokenCategory
            + toPaddedBytes(counter, 4) + toPaddedBytes(n, 4);
    for (int k = 0; k < n; k++) {
        bytes satoshiAmount = toPaddedBytes(tx.outputs[k].value, 9);
        bytes tokenCategory = tx.outputs[k].tokenCategory;
        bytes nftCommitment = tx.outputs[k].nftCommitment;
        bytes tokenAmount = toPaddedBytes(tx.outputs[k].tokenAmount, 9);
        bytes lockingBytecode = tx.outputs[k].lockingBytecode;

        pre = pre + satoshiAmount
                  + toPaddedBytes(tokenCategory.length, 4) + tokenCategory
                  + toPaddedBytes(nftCommitment.length, 4) + nftCommitment
                  + tokenAmount
                  + toPaddedBytes(lockingBytecode.length, 4) + lockingBytecode;
    }
    return sha256(pre);
}

contract Ledger(
    bytes ledgerTokenCategory, // 33 bytes, mutable capability appended
    int delay,
    pubkey pubkeyA,
    pubkey pubkeyB
) {
    function Update(
        int nextCounter,    // signer: refuse < 0 or > 2147483647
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

        bytes message = TAG_UPDATE + ledgerTokenCategory + nextCounterSerialized + nextDigest;
        require(checkDataSig(sigA, message, pubkeyA), "Update: bad signature A");
        require(checkDataSig(sigB, message, pubkeyB), "Update: bad signature B");
    }

    function Settle(int n) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Settle: identity mismatch, use Close to recover");

        verifyStateTermination(ledgerTokenCategory); // Channel NFT must be terminated

        int counter, bytes32 digest =
            parseStateCommitment(tx.inputs[this.activeInputIndex].nftCommitment);
        require(settlementHash(ledgerTokenCategory, counter, n) == digest, "Settle: shape does not match commitment");

        require(this.age >= delay, "Settle: grace period not expired");
    }

    function Close(sig sigA, sig sigB) {
        // No identity check: this branch allows cleaning up airdrops sent to the contract address.

        verifyStateTermination(ledgerTokenCategory); // Channel NFT must be terminated

        require(checkSig(sigA, pubkeyA), "Close: bad signature A");
        require(checkSig(sigB, pubkeyB), "Close: bad signature B");
    }
}
```

## Appendix C — Off-Chain Obligations

Enumerated because the contract cannot enforce them.

- **Genesis:** exactly one NFT, `mutable`, 36-byte commitment; no fungibles of the category; `delay` in excess of the close-path worst case; P2SH32 target preferred (P2SH20 works, P2S not).
- **Signer:** refuse counter `< 1` on the first update and non-increasing counters thereafter; refuse any `Settle` whose pinned prefix does not sum to the pot; refuse `n = 0` except deliberately.
- **Persistence:** retain the settlement *preimage*, not only its digest. A watchtower holding 32 bytes is useless.
- **Parity:** the off-chain settlement hash must be byte-identical to `settlementHash`, including the category, the 9-byte paddings and the field order. Emit preimage hex from both and diff before mainnet.
- **Builder:** select UTXOs by token, not by address; tokenless UTXOs are `Close`-only.

## License

[MIT No Attribution](https://opensource.org/license/mit-0/).

## Acknowledgments

The update layer is Decker, Russell & Osuntokun's[\[3\]](https://blockstream.com/eltoo.pdf). The outpoint-free authorisation pattern is adapted from the BCH/Monero swaplock; note that this construction uses plain data signatures rather than the adaptor signatures that first motivated them[\[19\]](https://raw.githubusercontent.com/LLFourn/one-time-VES/master/main.pdf). Thanks to the CashScript maintainers for user-defined functions, which let the two termination checks stay one body of code, and to the CashTokens authors for the commitment field the state lives in.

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
10. BCH network upgrade specifications, 2025 and 2026 batches, https://upgradespecs.bitcoincashnode.org/
11. CHIP-2021-05: Bounded Looping Operations, https://github.com/bitjson/bch-loops
12. CHIP-2025-05: Function Definition and Invocation Operations, https://github.com/bitjson/bch-functions
13. CHIP-2025-05: Re-Enable Bitwise Operations, https://github.com/bitjson/bch-bitwise
14. CHIP-2024-12: Pay to Script, https://github.com/bitjson/bch-p2s
15. BIP-68: Relative lock-time using consensus-enforced sequence numbers, https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki
16. BIP-112: CHECKSEQUENCEVERIFY, https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki
17. TierNolan: Re: Alt chains and atomic transfers, https://bitcointalk.org/index.php?topic=193281.msg2224949#msg2224949
18. CashScript language reference, https://cashscript.org/docs/language/contracts
19. Fournier, L.: One-Time Verifiably Encrypted Signatures A.K.A. Adaptor Signatures, https://raw.githubusercontent.com/LLFourn/one-time-VES/master/main.pdf

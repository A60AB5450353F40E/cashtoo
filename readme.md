# Cashtoo: Eltoo Channels on Bitcoin Cash

    Author: bitcoincashautist
    Last Edit Date: 2026-11-28 (revision 1)

**Abstract.** The Lightning Network (LN) invalidates superseded channel states by punishment: the party who broadcasts a stale state forfeits the channel balance. This requires asymmetric, per-state "toxic" data, forbids channel extension beyond two participants, and forces fee estimation at signing time. The simpler construction, eltoo, replaces punishment with supersession — any later state may respend any earlier one — but it has remained undeployed on Bitcoin (BTC) because it requires `SIGHASH_ANYPREVOUT`, which is still unactivated.

In this work, we present an equivalent capability on Bitcoin Cash (BCH) without any sighash change. An *outpoint-free authorisation* is obtained by combining `OP_CHECKDATASIG` over a contract-constructed message with native introspection over the spending transaction, giving floating transactions by composition rather than by a new signature flag. Channel state is held in a mutable CashToken NFT, which makes the channel address stable, the state unforgeable, and the watchtower payload a single non-toxic tuple of constant size.

The resulting construction is simpler to implement than LN, permits extension beyond two participants, removes fee estimation from the signing path, and requires no consensus change.

**Keywords:** Blockchain · Payment Channels · Layer 2 · Eltoo · CashTokens · Introspection · Bitcoin Cash.

## Introduction

The name is a portmanteau of Bitcoin *Cash* and *eltoo*.

Layer 2 protocols are built on one primitive: the ability to make an old state unenforceable. Bitcoin's original `nSequence` replacement was never consensus-enforced, so every deployed protocol solves it differently. The Lightning Network[\[1\]](https://lightning.network/lightning-network-paper.pdf) solves it with punishment: each channel state carries a revocation key for the state before it, and publishing an old state forfeits everything. Decker & Wattenhofer[\[2\]](https://tik-old.ee.ethz.ch/file/716b955c130e6c703fac336ea17b1670/duplex-micropayment-channels.pdf) solve it with decrementing timelocks in an invalidation tree.

Both are workable and both are awkward. Punishment introduces *toxic information*: each party stores data per state that must not leak, and must respond differently depending on which state the counterparty broadcast. That asymmetry is also what limits LN to two participants, since reacting to a misbehaving peer is combinatorial in a larger group.

eltoo[\[3\]](https://blockstream.com/eltoo.pdf) removes the asymmetry. No state is punished; every state is simply superseded by any later one. Both parties hold identical data, only ever the latest tuple, and no secret exists whose leak costs funds. Reaction is uniform regardless of which state is attacked, the protocol extends to $N$ participants, and fees are added at broadcast rather than estimated at signing.

It also needs transactions that can bind to any previous output with a matching script: `SIGHASH_NOINPUT`, later folded into `SIGHASH_ANYPREVOUT`[\[4\]](https://github.com/bitcoin/bips/blob/master/bip-0118.mediawiki). Eight years after the eltoo paper, APO remains unactivated and eltoo remains a specification.

BCH took the other path. It declined SegWit and deployed capabilities instead: `OP_CHECKDATASIG`[\[5\]](https://documentation.cash/protocol/forks/op_checkdatasig.html) in 2018, native introspection[\[6\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Add-Native-Introspection-Opcodes.md) and 64-bit integers[\[10\]](https://gitlab.com/GeneralProtocols/research/chips/-/blob/master/CHIP-2021-02-Bigger-Script-Integers.md) in 2022, CashTokens[\[7\]](https://cashtokens.org/docs/spec/chip) in 2023, targeted VM limits[\[8\]](https://github.com/bitjson/bch-vm-limits/) and 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) in 2025, then bounded loops[\[11\]](https://github.com/bitjson/bch-loops), functions[\[12\]](https://github.com/bitjson/bch-functions), bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) and P2S[\[14\]](https://github.com/bitjson/bch-p2s) in 2026.

Checkdatasig, native introspection and CashTokens are what make this work. Checkdatasig lets signers authorise a Script-built message. Introspection lets the contract verify the *shape* of the transaction that spends it. CashTokens provide an unforgeable per-channel identifier and a commitment holding channel state on a UTXO whose address never changes. Together they let a signature authorise a **state** rather than a transaction, which is what `SIGHASH_NOINPUT` was for.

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

Used by this implementation, required by none of the protocol:

| Capability | Since | Why used | Cost of omitting |
|---|---|---|---|
| Targeted VM limits[\[8\]](https://github.com/bitjson/bch-vm-limits/) | 2025 | operation-cost budget for the settle loop | fixed, small `n` |
| Bounded loops[\[11\]](https://github.com/bitjson/bch-loops) | 2026 | variable `n` | `n` as constructor argument, checks unrolled |
| Functions[\[12\]](https://github.com/bitjson/bch-functions) | 2026 | shared termination check | duplicated body |
| P2S[\[14\]](https://github.com/bitjson/bch-p2s) | 2026 | lifts the 1,650-byte unlocking standardness limit, needed only for heavily padded `Settle` | direct-to-miner for such settles |
| Bitwise operations[\[13\]](https://github.com/bitjson/bch-bitwise) | 2026 | nothing | nothing |
| 10,000-byte integers[\[9\]](https://github.com/bitjson/bch-bigint/) | 2025 | nothing | nothing |

`Setup` needs none of the 2025–2026 capabilities. The P2S output type itself is unused: the covenant only compares bytecodes to each other or to a constant, so the address type is irrelevant to correctness.

## The Channel Primitive

Two contracts, both P2SH32 for compactness and collision resistance. Compiled code is 85 bytes (`Setup`) and 226 (`Ledger`) before constructor arguments; with arguments, both redeem scripts exceed P2S's 201-byte locking-bytecode cap, so P2SH is forced regardless of preference. P2SH20 works unchanged.

**`Setup`** holds the funded pot. `Close` requires both parties' signatures over the real transaction. `Trigger` requires two datasigs over the state-0 commitment fixed at construction. The trigger exists only to defer the settlement timelock: if the funding output carried the settle branch, the clock would start at funding and an idle channel would expire. One hop of indirection means the clock starts only when a state is broadcast.

**`Ledger`** holds the pot after triggering, with `Update`, `Settle` and `Close`. Its state is a 36-byte NFT commitment:

$$
\underbrace{c}_{\text{counter, }4} \;\Vert\; \underbrace{d}_{\text{settlement digest, }32}
$$

The token category is the channel identifier. It is required on both the spent and the created UTXO of an update, so it authenticates the channel far more strongly than an address, which anyone can forge by airdrop. Thirty-six bytes fits the original 40-byte commitment limit.

`Update` is a ratchet. It requires $c_{next} > c$, preserves the pot, the bytecode and the NFT, and rotates the commitment to $c_{next} \Vert d_{next}$. It moves no value.

`Settle` requires that the transaction's first $n$ outputs hash to $d$, gated on `this.age >= delay`. It takes **no signature**: $d$ is a hash, so building a matching transaction requires already knowing the state, and the unforgeable NFT is what makes $d$ trustworthy. Anyone holding the shape can settle it.

`Close` requires both parties' signatures over the real transaction. It is the only path where a pot-funded fee needs no pre-agreement; on `Settle` the fee must be part of the signed shape.

`Settle` and `Close` burn the NFT explicitly. The output at the spending input's own index must carry it, still mutable, to `OP_RETURN` with zero value. Two facts make this airtight:

- Genesis creates exactly one mutable NFT and no fungibles. A mutable NFT without minting capability has at most one descendant, so pinning that descendant leaves no room for a survivor, including an immutable downgrade.
- The signed shape includes the burn (signer: `n ≥ i + 2`), which binds the shape to this ledger's position. One output list cannot satisfy two ledgers unless one shape contains the other channel's burn — which only a deliberate joint batch does.

## Transaction Flow

### Preparation

Parties agree the pot, `delay` and an initial split, then:

1. Instantiate `Ledger`; its locking bytecode becomes a `Setup` constructor argument.
2. Instantiate `Setup`.
3. Exchange the **trigger datasigs** and the **state-0 settlement shape**. Nothing is funded yet.
4. Fund and confirm.

Step 3 before step 4 is the reason the trigger floats. A pre-signed trigger transaction would commit to the funding txid, which a co-funder controls until publication. Rerolling their input signature would strand the exit. A datasig commits to no outpoint and survives.

### Activation

Either party, or anyone holding the datasigs, broadcasts `Trigger`, producing a `Ledger` output at counter 0. The attacker pays one fee and both wait `delay` blocks. This is the channel's griefing vector, not theft.

### Update

Both parties exchange datasigs over $(\textsf{TAG\_UPDATE} \Vert \text{category} \Vert c_{next} \Vert d_{next})$. The contract builds the message itself, so cross-channel replay is structurally impossible.

The predecessor is deliberately absent from the message. That is what lets a later update bind onto *any* earlier state output, skipping intermediates. Each instance reads only its own `activeInputIndex`, so many channels update in one transaction, and appended inputs and outputs pay the fee.

### Settlement

After `delay` blocks, anyone holding the shape broadcasts `Settle`:

- the ledger at its signed input index `i` — input 0 unless part of a signed joint batch;
- its burn at output `i`;
- the payouts;
- then any fee inputs and change.

The contract re-serialises the first $n$ outputs and compares them against $d$. Its arguments are only $n$ and optional padding; the shape is the transaction's own outputs.

The serialisation is fixed-width and deliberately not Bitcoin-compatible: 9-byte value and token amount, 4-byte length prefixes on variable fields, no CompactSize, no token bitfield. Neither this format nor a consensus-compatible one can tell a fungible-only output from one that also carries an empty-commitment immutable NFT, because introspection returns identical fields for both. That is harmless in a BCH-only pot.

### Theft Response

An attacker broadcasting a stale update $i$ creates a state output and starts its clock. The victim binds the latest update onto that output, whether or not it has confirmed. BCH has had no unconfirmed-chain limit since 2021[\[20\]](https://github.com/softwareverde/bitcoin-cash-chips/blob/master/unconfirmed-transaction-chain-limit.md), and this response double-spends the stale `Settle_i` before it becomes valid. Double-spending the stale update itself from its parent would not work: nodes reject a transaction that conflicts with one already in their mempool.

Exposure is `delay` blocks to detect and confirm the response. Extraction then takes a further `delay`.

Reaction is uniform. A watchtower needs the latest update tuple (counter, digest and two datasigs, 164 bytes) and no key. It pays the fee from its own coin.

### Close

`Close` signs the real transaction with `SIGHASH_ALL | SIGHASH_UTXOS`, committing to the outpoint. An *on-chain* update therefore voids it. Off-chain updates do not move the outpoint, though, and an untriggered channel sits on one `Setup` output for its whole life. A released `Close` signature stays valid until that outpoint is spent, so signers must not sign further updates in the meantime.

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
- **Multi-asset.** A UTXO holds one token category, so the pot splits into a `Ledger` holding all BCH plus one dust fragment per token. A fragment must recognise the ledger by its 33-byte mutable category at a fixed index, never by address or by bare category id. It must not hold an empty-commitment NFT alongside fungibles of the same category. Every fragment must be spent in the same `Settle` or `Close`.
- **Refresh and splicing.** A refresh function would have to omit the template check and validate the new script another way. If it resets the counter, the message must carry an epoch so datasigs cannot replay across incarnations.
- **Self-financing watchtowers** via a bounty output in the rebind.

## Validation

An independent review ran the full lifecycle against libauth's `BCH_2026_05` VM, with a separate implementation of the settlement hash. Every passing `Settle` is therefore a byte-for-byte agreement between the two.

- The trigger datasigs survived a re-rolled funding txid.
- One update tuple bound onto states 0, 3, 7 and 8.
- A keyless watchtower answered a stale state.
- Batched updates worked.
- Every row of the security table held.

The review also found the bugs fixed in this revision.

## Security Analysis

| Vector | Bound |
|---|---|
| Redirect the pot | digest over the settlement prefix |
| Reduce the pot | prefix only; a shortfall lands on the settler's change, so signers check the sum |
| Steal via stale state | rebind within `delay` |
| Co-spend one output list across settlements | burn inside the signed shape; signer rules `n ≥ i + 2` and no foreign burns outside a joint batch |
| NFT survives settlement | single descendant, pinned mutable to `OP_RETURN` at the spending index |
| Swap the settlement shape | digest; `n` is inside the preimage |
| Swap the channel | category in contract-built messages and in the burn |
| Replay a trigger as an update | disjoint tags; $0 > 0$ is false |
| Smuggle the NFT on update | category pinned on the output; single descendant |
| Counter overflow | `toPaddedBytes` aborts at $2^{31}$ |
| Unsettleable shape | signer VM-evaluates `Settle`; padding buys operation cost |
| No dispute window | $1 \le$ `delay` $\le 65535$ |
| Stale `Close` | no update after releasing a `Close` signature |

A shape with `n ≤ i` leaves the input index unpinned; with `n ≤ i + 1` it pins no payout. Either hands the pot to whoever settles, so signers must not emit one unless deliberate.

The design converts a punitive deterrent into a liveness obligation. Breaching costs one fee and gains nothing when answered, so griefing is cheap and unpunished. A watchtower that goes dark for `delay` costs the balance.

## Limitations

- **`delay` is a statute of limitations.** After it expires, a confirmed stale settlement is final.
- **Batched settlement needs jointly signed shapes**, each covering the others' burns, all signed in one session. Unilateral settles are one channel per transaction at input 0; `Close` remains the interactive joint exit.
- **Settle capacity.** `Settle` rebuilds the shape within an operation-cost budget of $(41 + \text{unlocking length}) \times 800$. Unpadded, that is roughly two dozen P2SH32 outputs. Padding buys more, but beyond 1,650 unlocking bytes it relies on the 2026 standardness change.
- **Envelope risk.** Two independent implementations of the settlement hash must agree byte-for-byte. A divergence bricks the channel at settle time. A diff harness is mandatory.
- **Variable `n` depends on loops.** Without them, `n` is fixed and the checks are unrolled. The protocol is unchanged.
- **Interactivity at open**, as with any shared 2-of-2 funding.

## Conclusion

The eltoo update layer is implementable on BCH today, with no consensus change. `SIGHASH_ANYPREVOUT` is replaced by `OP_CHECKDATASIG` over a contract-built message plus introspection over the spending transaction, and state is held in a mutable CashToken rather than in the script.

The result is simpler than Lightning: one stored tuple instead of per-state data, a uniform reaction, an $O(1)$ non-toxic watchtower payload, fees appended at broadcast, and no secret whose leak costs funds. It is not free. Punishment becomes liveness, settlement must be pre-agreed, and griefing is cheap.

Where BTC still waits on a signature flag, BCH gets the primitive by composition.

## Appendix A — `Setup`

Written in CashScript[\[18\]](https://cashscript.org/docs/language/contracts). Unlocking data is pushed in reverse declaration order, followed by the function selector; the artifact ABI is authoritative. `Trigger`: `<sigB> <sigA> <0>`. `Close`: `<sigB> <sigA> <1>`.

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
    bytes ledgerTokenCategory,      // 33 bytes, mutable capability appended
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

Unlocking data, as for Appendix A. `Update`: `<sigB> <sigA> <nextDigest> <nextCounter> <0>`. `Settle`: `<n> <padding> <1>`. `Close`: `<sigB> <sigA> <2>`.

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

// The burn at this input's index i must lie inside the shape (n > i): that is
// what binds the shape to this ledger and its position. n <= i + 1 pins no
// payout, so whoever settles chooses them.
function settlementHash(bytes ledgerTokenCategory, int counter, int n) returns (bytes32) {
    bytes pre = TAG_SETTLE + ledgerTokenCategory
              + toPaddedBytes(counter, 4) + toPaddedBytes(n, 4);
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
    bytes ledgerTokenCategory, // 33 bytes, mutable capability appended
    int delay,                 // raw OP_CSV operand: 1..65535 blocks
    pubkey pubkeyA,
    pubkey pubkeyB
) {
    function Update(
        int nextCounter,       // signer: refuse < 1 or > 2147483647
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
    function Settle(bytes unused padding, int n) {
        require(tx.inputs[this.activeInputIndex].tokenCategory == ledgerTokenCategory,
                "Settle: identity mismatch, use Close to recover");

        verifyStateTermination(ledgerTokenCategory);

        int counter, bytes32 digest =
            parseStateCommitment(tx.inputs[this.activeInputIndex].nftCommitment);
        require(settlementHash(ledgerTokenCategory, counter, n) == digest,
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

These are things the contract cannot enforce.

**Genesis**
- Exactly one NFT, `mutable`, with a 36-byte commitment, and no fungibles of the category.
- $1 \le$ `delay` $\le 65535$, sized above the worst-case close path. `delay` is a raw BIP68 operand: 0, 65536, bit 22 and bit 31 all remove or distort the window.

**Signer: counters**
- The first update has counter ≥ 1; counters strictly increase; never exceed 2147483647.

**Signer: settlement shape**
- Single-channel settles place the ledger at **input 0**; other indices exist only for deliberate joint batches. The burn sits at output `i`, the ledger's input index: mutable, `OP_RETURN`, zero value, empty commitment.
- `n ≥ i + 2`.
- No other token output — in particular no other channel's burn — unless co-signing a joint batch settlement whose every shape you sign in the same session.
- Pinned outputs sum to the pot minus any agreed fee.
- No output below dust.
- Payout scripts are used by no other channel or contract the counterparty could co-spend.
- `Settle` passes a local VM evaluation, with padding if needed.

**Signer: close**
- After releasing a `Close` signature for an outpoint, sign no update until that outpoint is spent.

**HTLCs**
- Expiry exceeds the worst-case close path plus `delay`.

**Persistence**
- Retain the settlement shape, not only its digest.

**Parity**
- The off-chain settlement hash must be byte-identical to `settlementHash`. Diff the preimage hex from both before mainnet.

**Builder**
- Select UTXOs by token, not by address.
- Place the ledger at its signed index.
- Use transaction version 2 and sequence `delay` on the `Settle` input.
- Append fee inputs after the covenant inputs.
- Tokenless UTXOs are `Close`-only.

## Revisions

**Revision 1**, from an independent validation:
- `Settle` and `Close` burn the NFT explicitly to `OP_RETURN` at the spending index, and in `Settle` the burn lies inside the hashed shape. This closes co-spending of one output list by two settlements and immutable-downgrade survivors.
- The settle loop was rewritten; the digest format is unchanged.
- `Settle` takes padding to buy operation-cost budget.
- The HTLC operand order is fixed.
- Theft response is a single rebind onto the stale output.
- Released `Close` signatures are now covered by a signer rule.
- Dependencies are corrected.
- Appendix C is extended.

## License

[MIT No Attribution](https://opensource.org/license/mit-0/).

## Acknowledgments

The update layer is Decker, Russell & Osuntokun's[\[3\]](https://blockstream.com/eltoo.pdf). The outpoint-free authorisation pattern is adapted from the BCH/Monero swaplock, which uses adaptor signatures[\[19\]](https://raw.githubusercontent.com/LLFourn/one-time-VES/master/main.pdf) where this construction uses plain data signatures. Thanks to mainnet_pat & Claude Fable for the validation report behind revision 1, to the CashScript maintainers for user-defined functions, and to the CashTokens authors for the commitment field the state lives in.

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

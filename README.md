<div align="center">

<sub>lagos / wat+1 / uplink stable</sub>

# maxx.exe

**Solana engineer and security researcher**

```
$ whoami
A builder with a blog problem.

I build on chain products and spend a lot of time figuring out how the
underlying systems work, where they fail, and why. Usually somewhere between
Rust, Solana, security and smart contracts.

I write about the things I build and the things I find along the way.
```

<sub>[mail](mailto:donm51353@gmail.com) / [x](https://x.com/maxxexee) / [github](https://github.com/maxxexee) / [linkedin](https://linkedin.com/in/samuel-o-3809b42a9) / [medium](https://medium.com/@fwmaxx)</sub>

</div>

---

## /what's running

| project | what | stage |
|---|---|---|
| **[helius starter kit](https://github.com/maxxexee/helius-starter-kit)** | three demos, each built around a measured edge case. `replay: false` drops `fromSlot`, `getAssetsByOwner` truncates at the page limit, and `total` reports the page count. 65 tests. | shipped / merged SDK fixes |
| **[vanta](https://github.com/maxxexee/vanta-mobile)** | android wallet paying through a zolana shielded pool. amount and recipient are not derivable from chain data. 15 self-audit findings mapped to code. | devnet / signed apk |
| **[pulselock](https://github.com/maxxexee/pulse-lock)** | every solana launch, scored 0 to 100 with the breakdown showing, alerts in 100 to 400 ms. read-only, no custody. | mainnet / fly.io |
| **[stakely](https://github.com/maxxexee/Stakely)** | two people bet each other. anchor escrow holds it, txline proof settles it. | devnet / hackathon |
| **[blackrail](https://github.com/maxxexee/blackrail)** | merchant gateway. addresses die after one use, so revenue is not a public ledger. | live |
| **[replayfloor](https://github.com/maxxexee/replayfloor)** | one-binary rust tool measuring the LaserStream replay window: median 864,167 slots on devnet against 3000 documented. | measured / devnet |
| **[agent-guardrails-lab](https://github.com/maxxexee/agent-guardrails-lab)** | where guardrails actually hold when a tool-using agent handles untrusted content. four controls, one canary, measured layer by layer. | public / measured |
| **[r3nzo](https://github.com/maxxexee/aml-compliance-agent)** | ofac screening inside a T3 enclave. only the verdict leaves. | testnet |
| **[attestRWA](https://github.com/maxxexee/rwas-interoperability)** | ownership proven on ethereum, acted on by creditcoin. no bridge to drain. | testnet |

---

## /paper trail

band protocol core team, jul 2025 to mar 2026. oracle feeds, cross-chain
integrity, cosmos sdk, turned into material a developer can use rather than
admire. monthly cadence, held to a kpi.

competitions: **1st of 29** (atlas, thirdweb). **2nd of 98** (palm usd, superteam
uae). **2nd of 24** (superteam germany).

a wallet-tracking framework, credited by name in onekey's "from $0 to $1M" after
foresight news researchers compiled and translated it.

---

## /open source

- **[kora](https://github.com/solana-foundation/kora)** [#855](https://github.com/solana-foundation/kora/pull/855) merged: pricing made a second rpc call for a fee the simulation already returned. it now reuses the simulated fee when the message is unchanged, saving one rpc call per quote and two per signing request.
- **[helius-sdk](https://github.com/helius-labs/helius-sdk)** [#401](https://github.com/helius-labs/helius-sdk/pull/401) merged: `total` from `getAssetsByOwner` is the page count, not the result size. [#428](https://github.com/helius-labs/helius-sdk/pull/428) merged: types allow null for unset royalty target, delegate and edition nonce.
- **[laserstream-sdk](https://github.com/helius-labs/laserstream-sdk)** [#162](https://github.com/helius-labs/laserstream-sdk/pull/162) fixed in #168, co-author: replay covers ~48 hours, not 3000 slots.
- **[surfpool](https://github.com/solana-foundation/surfpool)** [#1014](https://github.com/solana-foundation/surfpool/pull/1014), [#1042](https://github.com/solana-foundation/surfpool/pull/1042), [#1044 to #1048](https://github.com/solana-foundation/surfpool/pulls?q=author%3Amaxxexee) open: RPC fixes covering account encoding, websocket unsubscribe, block limits, token filter validation, base58 data size, cost units and future slots. [#1015](https://github.com/solana-foundation/surfpool/issues/1015) closed, fixed in #1019: accounts omitted on failed simulation.
- **[whirlpools](https://github.com/orca-so/whirlpools)** [#1441](https://github.com/orca-so/whirlpools/pull/1441) open: `resetPositionRangeInstructions` builds a transaction the program rejects when fees or rewards are owed.
- **[token-2022](https://github.com/solana-program/token-2022)** [#1646](https://github.com/solana-program/token-2022/pull/1646) closed, covered by #1610: `getExtensionTypes` throws on mints padded to `Multisig::LEN`.

## /stack

```
daily:    typescript, node, react, solana, anchor
strong:   rust, kotlin, solidity, foundry, express, postgres, openapi + zod
working:  python, yellowstone grpc, fly.io, github actions
```

---

```
> nothing here is anonymous. nothing here is untraceable.
> a claim is checkable or it doesn't ship.
```

<sub>the long-form lives on [medium](https://medium.com/@fwmaxx). the build logs live on [x](https://x.com/maxxexee).</sub>

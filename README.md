# QORA

**Quantum-resistant vaults for BEP-20 tokens on BNB Smart Chain.**

`TESTNET LIVE` · `CONTRACTS VERIFIED` · `NOT AUDITED` · `MAINNET NOT DEPLOYED`

Qora is a self-custody vault where every outbound action needs two independent keys: the owner wallet (ECDSA) and a one-time WOTS+ signature verified on chain with keccak256. A stolen wallet key alone cannot move funds. The second key is derived on the user's device from a separate 24-word mnemonic and never leaves the client.

> **December 2026 — testnet proof.** A vault was created on BSC testnet and moved through deposit, withdraw, send, ColdNote funding and claiming, recovery change and re-key. Nine transactions confirmed. Every link is below.

## Architecture

```mermaid
flowchart LR
  Owner["Owner wallet<br/>ECDSA"] -->|"approve / call"| Vault["QoraVault<br/>per-owner clone"]
  Key["One-time key<br/>WOTS+ leaf"] -->|"signature"| Vault
  Vault -->|"root check"| Verifier["WotsVerifier<br/>keccak256"]
  Vault -->|"transfer"| Token["BEP-20 token"]
  Factory["QoraFactory"] -->|"EIP-1167 clone"| Vault
  Vault -->|"mint / burn"| Receipt["QoraReceipt<br/>non-transferable"]
```

The signature binds the exact action: chain, vault, key generation, leaf, action code, token, recipient, amount and extra data. A proof cannot be moved to another vault, chain or amount.

```mermaid
sequenceDiagram
  autonumber
  participant O as Owner
  participant A as App + SDK
  participant V as QoraVault
  participant T as BEP-20
  O->>A: Unlock vault key
  A->>V: Read nextLeaf and generation
  A->>A: Build digest and WOTS+ signature
  A->>V: withdraw(token, amount, sig)
  V->>V: Verify leaf, signature and Merkle root
  V->>T: Transfer tokens
```

## Testnet deployment

BNB Smart Chain testnet, chain 97. All protocol contracts are verified on BscScan.

| Contract | Address | Status |
| --- | --- | --- |
| `QoraFactory` | [`0x31bB445e596605f2D65c4F7B4395967a2f1C9579`](https://testnet.bscscan.com/address/0x31bB445e596605f2D65c4F7B4395967a2f1C9579#code) | Verified |
| `QoraVault` implementation | [`0x2B6afef5ee9B71C9571E0aB6FAB622144022151D`](https://testnet.bscscan.com/address/0x2B6afef5ee9B71C9571E0aB6FAB622144022151D#code) | Verified |
| `tUSDT` mock | [`0x294d9E2046cDFa033DB81EDf81DbF007d46Ffe99`](https://testnet.bscscan.com/address/0x294d9E2046cDFa033DB81EDf81DbF007d46Ffe99#code) | Verified, no value |
| `tUSDC` mock | [`0xEF475adff8B61c3E367172779717F1b1c4518AE1`](https://testnet.bscscan.com/address/0xEF475adff8B61c3E367172779717F1b1c4518AE1#code) | Verified, no value |
| Fee-on-transfer mock | [`0xfde1caF84886E070BDdf7239e2AEB6221280e0fc`](https://testnet.bscscan.com/address/0xfde1caF84886E070BDdf7239e2AEB6221280e0fc#code) | Verified, no value |

The vault used for the proof below is [`0x86b1a0f25Fafc0C30cd02b61187706EAD6f7aF45`](https://testnet.bscscan.com/address/0x86b1a0f25Fafc0C30cd02b61187706EAD6f7aF45).

## End-to-end proof

```mermaid
sequenceDiagram
  autonumber
  participant O as E2E owner
  participant F as QoraFactory
  participant V as QoraVault
  participant T as tUSDT
  O->>F: createVault(opsRoot, voucherRoot, seeds, recovery)
  O->>T: approve
  O->>V: deposit 1,000 tUSDT
  O->>V: withdraw 100 + WOTS+ signature
  O->>V: send 50 + WOTS+ signature
  O->>V: fund ColdNote 200 + WOTS+ signature
  O->>V: claim ColdNote 25 + voucher signature
  O->>V: setRecovery + WOTS+ signature
  O->>V: rekey + WOTS+ signature
```

| Step | Transaction | Block | Gas |
| --- | --- | --- | --- |
| Create vault | [`0x69f0…3568`](https://testnet.bscscan.com/tx/0x69f0fee885a0cacc1cf2e8bce6daa358a1ac027f74a22eea2799120ffaf23568) | 148080394 | 296,523 |
| Approve tUSDT | [`0x1660…82e`](https://testnet.bscscan.com/tx/0x1660514e09059a9360ba984acc34acaf6f2255fc23eeca109fa04d85582ce82e) | 148080405 | 46,378 |
| Deposit 1,000 | [`0x39e3…4ad6`](https://testnet.bscscan.com/tx/0x39e35b7ae37583abc9cbeae96b409e2a7e34bee50535db55bc5902c24b254ad6) | 148080415 | 606,247 |
| Withdraw 100 | [`0xcbf3…664d`](https://testnet.bscscan.com/tx/0xcbf331d6d6c5a68eba31125161b87c59a15f9a1744b5fafa020eed2b8219664d) | 148080426 | 293,987 |
| Send 50 | [`0x55a0…0579`](https://testnet.bscscan.com/tx/0x55a0d5426c083f20143739ad3ff4c39e260e6b25bc02f39148afe54aa94e0579) | 148080437 | 300,295 |
| Fund ColdNote 200 | [`0x278b…6062`](https://testnet.bscscan.com/tx/0x278b44c0005aae3bd5bb0af14e579a80fad996e06d1942c8ce787ee9fb846062) | 148080447 | 276,802 |
| Claim ColdNote 25 | [`0x7cbc…f9be`](https://testnet.bscscan.com/tx/0x7cbc36fc4e35fffa24b2835d5b76c9b0fa51bd6c170634d17e141fdbd591f9be) | 148080449 | 295,452 |
| Set recovery | [`0x3592…fe0a`](https://testnet.bscscan.com/tx/0x3592ec307a1c313bfb5cbd1fcefef03599dfc6fbd0a312c9018df1416f0cfe0a) | 148080460 | 232,629 |
| Re-key | [`0x032e…42f2`](https://testnet.bscscan.com/tx/0x032eaebbf5e6630cf0ae8e4686198499c759e661e1f496bbbebbf5ca29ef42f2) | 148080474 | 262,243 |

Final on-chain state after the re-key:

| Metric | Value |
| --- | --- |
| Generation | `1` |
| Next leaf | `0` |
| ColdNote generation | `2147483649` (`0x80000001`) |
| Vault tUSDT balance | `825` |
| ColdNote budget | `175` |
| Receipt supply | `650` |
| Owner tUSDT | `100` |
| Recipient tUSDT | `75` |

Recovery is time-locked for 180 days, so it is covered by the Foundry time-warp test rather than a live testnet transaction. The invariant `vault balance ≥ receipt supply + ColdNote budget` holds (`825 ≥ 650 + 175`).

## Stack

```mermaid
flowchart TB
  subgraph Contracts
    Solidity["Solidity 0.8.28"] --> Foundry
    Foundry --> OpenZeppelin["OpenZeppelin 5.1"]
  end
  subgraph SDK
    TypeScript --> WOTS["WOTS+ / keccak256"]
    TypeScript --> Viem
    TypeScript --> HashWasm["hash-wasm"]
  end
  subgraph Interfaces
    Next["Next.js 16"] --> React["React 19"]
    Next --> Tailwind["Tailwind CSS 4"]
    Tauri["Tauri 2"] --> React
    Next --> Wagmi["wagmi / viem"]
    Next --> Privy
  end
  Contracts --> SDK
  SDK --> Interfaces
```

| Layer | What |
| --- | --- |
| Contracts | Solidity, Foundry, OpenZeppelin, EIP-1167, CREATE2 |
| Cryptography | WOTS+ (w=16, n=32, 67 chains), Merkle height 10, keccak256 with domain tags |
| SDK | TypeScript, viem, hash-wasm, BIP39, encrypted keystore |
| Web | Next.js 16, React 19, Tailwind CSS 4, wagmi, Privy |
| Desktop | Tauri 2, Vite, React |
| Keys | Client-side only; no backend or database ever sees the mnemonic |

## Quality

| Check | Result |
| --- | --- |
| Foundry | 24 tests, including 128,000 invariant calls |
| SDK | 13 tests, cross-language vectors shared with Foundry |
| Coverage | `QoraVault` 99.31%, `WotsVerifier` 100%, factory/receipt 100% lines |
| Static analysis | Slither 0 high / 0 medium |
| Verifier gas | ~155,000 gas, below the 350,000 target |
| CI | GitHub Actions: typecheck, SDK tests, lint, build, Foundry tests |

## Security

Protected against a stolen wallet key alone, a leaked wallet seed alone, a quantum attack on ECDSA, and replay across chains, vaults or leaves. The owner wallet and the recovery address are still ECDSA. If both the wallet key and the vault mnemonic leak, funds can move. Tokens outside the vault and the BEP-20 contracts themselves are not protected. The contracts have not been audited; do not use them with real funds.

## Repositories

- Main repository: [QoraLab/qora](https://github.com/QoraLab/qora)
- Contracts notes: [contracts/README.md](https://github.com/QoraLab/qora/blob/main/contracts/README.md)
- License: MIT

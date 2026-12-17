<p align="center"><img src="banner.png" alt="7TYPX Research" width="100%"></p>

**Independent cryptographic security research.**
Bitcoin wallet software, post-quantum exposure of crypto funds, reproducible methods.

### How we work
- **Evidence first.** Every report ships with its artifacts and `SHA256SUMS`. Every number can be reproduced.
- **Honest limits.** "Not found" is not "clean". Each report states what was tested and what was not.
- **Private disclosure.** Maintainers see findings first. Default window: 90 days.
- **Signed.** Reports carry detached Ed25519 + ML-DSA-65 signatures.

### Repositories
| Repository | What |
|---|---|
| [open-core](https://github.com/7TYPX/open-core) | Reports R-001 and R-002 on Electrum, the code and data to reproduce them, and `7typx-verify`, which checks our Ed25519 + ML-DSA-65 signatures. MIT for the code, CC BY 4.0 for the documents. |
| [ecdlp-l12-verification](https://github.com/7TYPX/ecdlp-l12-verification) | Runnable independent checks of the claims in the L[1/2] elliptic curve discrete logarithm preprint (hexagon:2612.02490v1). Standard-library Python, no dependencies. |

### Credits
| Date | Project | What |
|---|---|---|
| Dec 2026 | [Electrum](https://github.com/spesmilo/electrum) | Out-of-range invoice timestamps could stop a wallet from opening. Reported by 7TYPX Research, fixed in [#11372](https://github.com/spesmilo/electrum/pull/11372). |

### Verify us
Lab root key (Ed25519 + ML-DSA-65):
```
7TYPX-SH59-WVU8-C4H9-LEQG-VVJ3-9GHM-QYDD-83AX
```
Published at [7typx.com/#keys](https://7typx.com/#keys).

### Contact
Security reports: security@7typx.com · General: hello@7typx.com · [7typx.com](https://7typx.com)

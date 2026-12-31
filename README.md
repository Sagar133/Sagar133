<h1 align="center">Hi, I'm Sagar 👋</h1>
<p align="center">
  <b>Senior Blockchain Developer & AI Engineer</b><br/>
  Smart contracts, DeFi settlement, tokenized real-world assets and post-quantum wallet security
</p>

<p align="center">
  <a href="https://sagarbehara.com/"><img src="https://img.shields.io/badge/Portfolio-sagarbehara.com-FF8168?style=flat" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/sagarbehara/"><img src="https://img.shields.io/badge/LinkedIn-sagarbehara-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Based%20in-India-555?style=flat" alt="India"/>
</p>

---

### What I work on

- **Production protocols:** worked on the Chiliz Chain genesis contracts (staking, governance, rewards, tokenomics), and built the Socios.com non-custodial account-abstraction wallet and MahaDAO governance. External audits by CertiK and Halborn are linked below.
- **Onchain backends and APIs:** transaction decoding, call-trace analysis and replay for DeFi trading
- **EVM smart contracts:** settlement, permit-based approvals, token standards, gas-optimised Solidity and inline assembly
- **Real-world assets:** compliant security tokens and vault standards across EVM chains and Solana
- **Wallet security:** what signed transactions leak, and smart-account defences against quantum attacks
- **AI engineering:** LLM-powered tools and agents that sit alongside on-chain systems

### Production work

| Project | What I built | Security audits |
| --- | --- | --- |
| **[Chiliz Chain](https://docs.chiliz.com/learn/about-chiliz-chain/security-audits)** | Genesis system contracts for Chiliz Chain, the sports and fan-token L1: staking, governance, rewards and tokenomics | [Halborn: Chiliz audits](https://www.halborn.com/audits/chiliz) · [Chiliz audit list](https://docs.chiliz.com/learn/about-chiliz-chain/security-audits) |
| **Chiliz Price Oracle** · [docs](https://docs.chiliz.com/develop/advanced/get-asset-and-fan-token-prices/reading-prices#step-1-find-the-oracle-address) · [live tracker](https://price-oracle-tracker.vercel.app/?network=mainnet) | On-chain price oracle contracts for Chiliz Chain (`OracleFactory`, `PriceFeed`) that publish asset and fan-token prices for dApps to read, plus a live tracker of the feeds on mainnet | [Halborn: Oracle Contracts](https://www.halborn.com/audits/chiliz/oracle-contracts-40e905) |
| **[Socios.com](https://www.socios.com/)** | Non-custodial wallet built on account abstraction (smart-contract accounts) for the Socios.com fan-token app on Chiliz Chain | — |
| **[MahaDAO](https://skynet.certik.com/projects/mahadao)** | Governance contracts for MahaDAO, the protocol behind the ARTH stablecoin | [CertiK audit](https://skynet.certik.com/projects/mahadao) · [Announcement](https://medium.com/mahadao/certik-completes-mahadao-smart-contract-audit-d8664034f3a7) |

### Open-source contributions

| Project | What I contributed | Stack |
| --- | --- | --- |
| **[problems-of-life](https://github.com/tinyhumansai/problems-of-life)** · [my merged PRs](https://github.com/tinyhumansai/problems-of-life/pulls?q=is%3Apr+author%3ASagar133+is%3Amerged) | Eight merged pull requests, mostly on the checker that reviews new scientific problems before they are published. It now refuses goals that have a counterexample ([#140](https://github.com/tinyhumansai/problems-of-life/pull/140), which caught 12 false goals among the 73 I tested) and goals that fail their own example ([#116](https://github.com/tinyhumansai/problems-of-life/pull/116)). | Python, GitHub Actions |
| **[Tether WDK: EIP-7702 gasless wallet](https://github.com/tetherto/wdk-wallet-evm-7702-gasless)** · [#107](https://github.com/tetherto/wdk-wallet-evm-7702-gasless/pull/107) · [#108](https://github.com/tetherto/wdk-wallet-evm-7702-gasless/pull/108) | Two security fixes to Tether's Wallet Development Kit, merged. The wallet signs typed data as the user's own address, so signing an ERC-4337 user operation's typed data authorised that operation without any of the paymaster or fee checks. `signTypedData` now refuses user operations, for EntryPoint v0.8 and v0.9. Separately, a per-call `delegationAddress` could make the wallet sign an EIP-7702 authorisation for a different contract than the account's; it is now refused before anything is signed. | JavaScript, ERC-4337, EIP-7702, EIP-712 |
| **[Tether WDK: TRON wallet](https://github.com/tetherto/wdk-wallet-tron)** · [#101](https://github.com/tetherto/wdk-wallet-tron/pull/101) | Fee-safety fix to Tether's Wallet Development Kit, merged. The user's fee cap was only compared with an estimate, so a contract call that used more energy than expected could cost more than the cap. `transactionMaxFee` now also limits the `fee_limit` the wallet signs. | JavaScript, TRON |
| **[Tether WDK: Solana gasless wallet](https://github.com/tetherto/wdk-wallet-solana-gasless)** · [#48](https://github.com/tetherto/wdk-wallet-solana-gasless/pull/48) · [#49](https://github.com/tetherto/wdk-wallet-solana-gasless/pull/49) | Two fixes to Tether's Wallet Development Kit, merged. A signed transaction that paid the paymaster more than once was checked against `transactionMaxFee` using only the first payment; the check now uses the total. `signTransaction` also now throws if the paymaster returns a different transaction from the one the wallet signed. | JavaScript, Solana |
| **[Tether WDK: Safe multisig wallet](https://github.com/tetherto/wdk-wallet-multisig-safe)** · [#71](https://github.com/tetherto/wdk-wallet-multisig-safe/pull/71) | Security fix to Tether's Wallet Development Kit, merged. A coordinator could return a proposal for another Safe with the same signer, and the wallet would approve, reject or execute it. It now acts only on proposals for its own Safe. | JavaScript, Safe, ERC-4337 |
| **[OpenZeppelin Relayer](https://github.com/OpenZeppelin/openzeppelin-relayer)** · [#1047](https://github.com/OpenZeppelin/openzeppelin-relayer/pull/1047) | Gas-price fix, merged. Replacing a pending transaction by speed alone raised its price to the minimum bump without checking `gas_price_cap` again, so it could go above the cap. The relayer now returns a validation error, for both legacy and EIP-1559 pricing. | Rust, EVM |

### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[threatscope](https://github.com/Sagar133/threatscope)** · [hack analyses](https://sagarbehara.com/threatscope/) · [audit your contract](https://sagarbehara.com/threatscope/#audit) | How the biggest blockchain hacks worked (Binance, Bybit, KelpDAO, Euler, Nomad), with transaction hashes, chain state before and after, and what a reviewer should check. Also an open-source (MIT) scanner: paste Solidity, a GitHub URL or a verified contract address and get a first-pass audit in seconds, run entirely in the browser. It resolves inheritance and library imports, works out who can call each entry point, maps what's at risk, builds a STRIDE threat model and a clickable function call graph, and gives findings and a 0–100 score. Run on OpenZeppelin Contracts, Community Contracts and Uniswap Hooks, with findings checked by hand; catches all 18 bug classes in a planted-bug test suite. Also a CLI with Markdown and JSON output. | JavaScript, Node.js, Web Workers, esbuild, Solidity parser, Sourcify, GitHub Actions |
| **[tollgate](https://github.com/Sagar133/tollgate)** · [live demo](https://sagar133.github.io/tollgate/) | Per-request stablecoin payments for AI agents on Base: hash-chain payment channels behind HTTP 402 (x402), an ERC-4337 account signed with post-quantum WOTS+ keys, gas paid in USDC through a Chainlink-priced paymaster, and a Claude agent with a spending limit it cannot override, graph memory and creator tipping. The live demo forks Base mainnet inside your browser and runs every flow there. | Solidity, Foundry, TypeScript, Claude API (Anthropic SDK), ERC-4337, x402, Docker Compose, Anvil, viem, Tevm, SQLite (WASM), Express, Vite, Vitest |
| **[private-policy-keystore](https://github.com/Sagar133/private-policy-keystore)** · [draft standard](https://github.com/ethereum/ERCs/pull/2413) | A runnable model of a draft Ethereum standard by Vitalik Buterin and Nicolas Consigny, where many accounts share one set of signing rules without looking linked. Its core program is written three times, in Solidity, TypeScript and leanVM with post-quantum signatures, and checked against shared test cases that any other implementation can run. Independent and unaudited, and not private yet: leanVM's proofs are not zero knowledge today. | Solidity, Foundry, TypeScript, Rust, leanVM |
| **[fillwatch](https://github.com/Sagar133/fillwatch)** | Explains why a 0x Settler trade failed onchain. It decodes the route, finds the failing call in the trace, checks the wallet's state before the block, and replays the trade to test what would have changed the outcome. It returns a diagnosis code, who has to act, a fix and onchain evidence. Tested on every failed Settler transaction in ~500 mainnet blocks. CLI, HTTP API and web page. | TypeScript, viem, Hono, EVM traces |
| **[Chiliz Chain v2](https://github.com/chiliz-chain/v2)** · [website](https://www.chilizchain.com/) · [explorer](https://chiliscan.com/) | The Chiliz Chain v2 node client together with its genesis system contracts for staking, governance, rewards and tokenomics. | Go, Solidity, Docker |
| **[0x settler](https://github.com/Sagar133/0x)** · [live demo](https://sagar133.github.io/0x/) | A small settlement contract modeled on 0x Settler: sign one Permit2 message, the settler swaps through a Uniswap V3 pool and pulls your tokens only inside the pool's callback. Includes gas benchmarks and a deep dive on the assembly. | Solidity, Foundry, Permit2, Uniswap V3 |
| **[rwa-standards](https://github.com/Sagar133/rwa-standards)** · [live demo](https://sagar133.github.io/rwa-standards/) | One RWA portfolio (stocks, land, rented storage buildings) tokenized under ERC-7943, ERC-3643, ERC-1400, ERC-4626/7540 and Solana Token-2022, with a side-by-side comparison. | Solidity, Rust, TypeScript |
| **[quantum-signing-threat](https://github.com/Sagar133/quantum-signing-threat)** · [live demo](https://sagar133.github.io/quantum-signing-threat/) | Shows how your public key leaks from every signed Ethereum transaction, plus a password-owned smart account as a first defence against quantum attacks. | Solidity, Foundry, JavaScript |

### Tech stack

<p>
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white" alt="Solidity"/>
  <img src="https://img.shields.io/badge/Foundry-1C1C1C?style=flat&logo=ethereum&logoColor=white" alt="Foundry"/>
  <img src="https://img.shields.io/badge/Hardhat-FFF100?style=flat&logo=hardhat&logoColor=black" alt="Hardhat"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Solana-9945FF?style=flat&logo=solana&logoColor=white" alt="Solana"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Chainlink-375BD2?style=flat&logo=chainlink&logoColor=white" alt="Chainlink"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/AWS-FF9900?style=flat" alt="AWS"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat&logo=anthropic&logoColor=white" alt="Claude API"/>
  <img src="https://img.shields.io/badge/MERN-47A248?style=flat&logo=mongodb&logoColor=white" alt="MERN (MongoDB, Express, React, Node.js)"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat&logo=vitest&logoColor=white" alt="Vitest"/>
</p>

### Get in touch

Open to interesting protocol, RWA and AI work. The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/sagarbehara/).

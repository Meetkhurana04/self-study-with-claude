# Foundations of Blockchain Technology: Paper 11686, exam Tue 23 Dec, 2–5 PM

## Exam pattern (assumed, same as IES/OB/Cyber)
3 hr, 70 marks. Q1 compulsory 7×2 = 14, then one question from each Section A/B/C/D (14 each, usually 2×7).
⚠️ **The syllabus has 5 units but the paper has 4 sections**, so we don't know which units each section covers. Likely guess: Units II and III merged (the crypto basics are small), or Unit V folded into IV. **Because of that, no unit gets skipped**; every unit gets at least one solid answer.

## Evidence (what the plan is built on)
| Source | Weight | What it tells us |
|---|---|---|
| Syllabus (`sources/blockchain-syllabus.txt`, from Meet's screenshot) | 🔥🔥🔥 | The only scope we have. No PYQ, so **syllabus lines + course outcomes = question predictions** |
| Course outcomes CO1–CO6 | 🔥🔥 | The COs basically read like questions: CO2 "differences between PoW and PoS", CO5 "EVM and its benefits", CO6 "SNARK, Zcash, applications", CO3 "benefits of crypto basics against attacks", CO4 "properties of Bitcoin and Ethereum" |
| Syllabus origin: same as **VIT BCSE324L** (web search: its deck has Garay + RLA) | 🔥 | Textbook = Narayanan et al. (Princeton). Unit I is the theory part (Garay backbone) |
| **6 other-university papers** (`sources/blockchain-pyq-other-univ.txt`): AKTU KCS-714 2021-22, RGPV CS-802 2022, VTU M.Tech 2022, PTU MCA 2023, MRCET R18 ×3 models, Blockchain Council sample | 🔥🔥 | Different syllabi, but they show **what examiners ask on shared topics**. Repeats across universities = safe bets (see "PYQ heat" below) |
| Question banks (`sources/blockchain-qbank-job.txt` 36 interview Qs, `blockchain-qbank-extra.txt` 104 business-textbook Qs) | ⚪ | Good only for 2-mark definitions (M1/M4/M5/M6) and application wording (M10). **The job bank's answers are wrong in places** (Q14, Q30, Q32), so don't learn from them |
| Our own university PYQ / pre-univ | ❌ | Not available. **Ask Meet whether a pre-univ paper for Blockchain is coming** |

## Sources
- Drive folder "BLOCKCHAIN" (from a friend): https://drive.google.com/drive/folders/1FQUP9CeFCSBeuAUIZ2OZRTMgVVb3yCcu
- `sources/blockchain-u1-notebook.txt`: ⭐ **class notebook for THIS syllabus** (handwritten, transcribed by Claude from images). Covers BC basics, hashing properties, P2P, Byzantine generals, consensus + competing chains + orphan blocks, Bitcoin (halving, nonce, target, 10^-23 probability maths, mining pools, nonce range), Merkle tree, block header, BC types, **layered + concise abstract model**, **Garay model (formula)**, RLA (heading only, blank), crypto sym/asym/hash, Solidity/ABI/bytecode/state variables, Intel SGX. Page 30: "Rest Unit II & III from Notes pdf" (we don't have that PDF)
- `sources/blockchain-u2-hashcash-pow.txt`: GfG + ChatGPT printouts. PoW (Hashcash, target, nonce, 2016-block difficulty), PoS (coin-age, nothing-at-stake), **hybrid PoW+PoS (Decred, Horizen)**, PoB, PoET, PoW attacks (51%, selfish mining, eclipse)
- `sources/blockchain-u2.txt`: GfG scans, about 40% garbled. Same PoW/PoS/PoB/PoET material
- `sources/blockchain-u3-permissioned.txt`: clean. **Byzantine generals (3 and 4 generals), Lamport–Shostak–Pease, PBFT (3 phases, view change)**, Paxos/Raft, state machine replication, permissioned vs permissionless
- `sources/blockchain-u4-security.txt` + `blockchain-u4-financial.txt`: another syllabus (Hyperledger security, SGX, Ripple vs Stellar, KYC). Mostly off-syllabus; a few lines on ZKP/zk-SNARK/Zcash
- `sources/blockchain-u4-cryptography.txt`: ❌ empty. The 61 MB scanned PDF couldn't be read (Drive limit). If Meet downloads it to ~/Downloads, Claude can render the pages locally (PDFKit) and read them
- Textbook (Narayanan, *Bitcoin and Cryptocurrency Technologies*) for U2/U3 [B]
- `sources/blockchain-pyq-other-univ.txt`: 6 other-university papers (the PYQ heat source). Drive subfolder "Previous year Question paper of other university"
- `sources/blockchain-qbank-job.txt` (interview Q&A, answers unreliable) · `sources/blockchain-qbank-extra.txt` (business textbook chapters 2–22; in scope: Ch4 51–88, Ch5 89–132, Ch7 165–192, Ch11 273–292, Ch17–20 457–576)

## Notes coverage vs syllabus (honest)
| Unit | In the notes? | Teach from |
|---|---|---|
| U1 Consensus, Byzantine agreement, abstract models, Garay, RLA, PoW as random oracle, consistency/liveness/fairness, PoS, hybrid | 🟢 consensus/BGP/PBFT/PoW/PoS/hybrid · 🟠 Garay (formula only) · 🔴 RLA, random oracle, formal properties | [N] + [B] for the theory |
| U2 Hashing, signatures, encryption | 🟠 hash properties + sym/asym/hash diagrams (notebook) · 🔴 signature schemes | [N] + [B] (Narayanan ch 1) |
| U3 Bitcoin, wallet, Merkle, mining hardness, verifiability, anonymity, forks, double spending, maths | 🟢 mining/nonce/target/probability, Merkle, forks/orphan, 6 confirmations, halving · 🔴 wallets, SPV, anonymity, double-spend maths | [N] + [B] |
| U4 Ethereum, EVM, wallets, smart contract attacks, sidechain | 🟠 Solidity/ABI/bytecode/gas · 🔴 EVM, attacks, sidechain | mostly [B] |
| U5 ZKP, zk-SNARK, IoT/medical/DNS apps, future, Zcash | 🟠 healthcare + supply chain apps, thin ZKP lines · 🔴 the rest | mostly [B] |

→ Overall about 40% [N] and 60% [B]. **RLA model:** the notes leave it blank and the web has no clear definition (the only "RLA" found is *Reconfiguration Lattice Agreement*). We will NOT make it up; only a safe 2-mark line goes in, marked as unsure.

## 🔥 PYQ heat (6 other-university papers + 2 Q banks, analysed 20 Dec)
| Signal | Topic | Times asked (sources) | Maps to |
|---|---|---|---|
| 🔥🔥🔥 | Smart contracts (definition, characteristics, working, DAO, Ricardian) | 5 universities | M8 |
| 🔥🔥🔥 | Blockchain elements / components / architecture (neat diagram) | 4 universities, ~20 Qs | M1 |
| 🔥🔥 | Public vs private (types of blockchain) | 3 + both Q banks | M1 |
| 🔥🔥 | Bitcoin transactions (+ script ×2, coinbase) | 3 | M6 |
| 🔥🔥 | PoW process · PoW vs PoS · 51% attack | 3 + Q banks | M4 |
| 🔥🔥 | Distributed consensus · Byzantine / LSP BFT | 3 / 2 | M2 |
| 🔥🔥 | Hash function properties · digital signature · asymmetric crypto | 3 | M5 |
| 🔥🔥 | Limitations + applications (business network, KYC, healthcare, supply chain) | 3 + 31 Q-bank Qs | M10 |
| 🔥 | Double spending · Merkle tree | 2 each | M6 |
| 🔥 | Wallets (types) | MRCET ×3 | M6/M7 |
| 🔥 | EVM memory parts · Ethereum accounts types · Solidity modifiers · Bitcoin vs Ethereum | 1–2 each | M7 |
| ⚪ | Garay model ("GRAY model", VTU) | 1 | M3 |
| ⚪ | ZKP / zk-SNARK / Zcash | 0 | M9: other universities' syllabi don't have it, but **ours does (CO6)**, so prep it anyway |
| ❌ skip | Hyperledger (Fabric/Sawtooth/Corda), BIPs, Bitcoin investing, tokens/NFT/CBDC/tax/audit, IoT protocols, CAP theorem | many, but **not in our syllabus** | OFF |

**Reading:** other papers lean heavily toward M1, M6, M8 (smart contracts) and M10. Our syllabus adds M3 and M9 (theory + ZK), which only our own examiner would ask. They are CO lines, so they stay P0, at "one solid 7-marker each" depth.

## 🎯 Top predicted questions (estimate: PYQ heat + CO wording + flip)
1. Differentiate PoW and PoS (+ hybrid) (CO2) [M4]
2. Explain EVM and its benefits / Bitcoin vs Ethereum (CO5) [M7]
3. Smart contracts: working + attacks/vulnerabilities (e.g. reentrancy/DAO) [M8]
4. Blockchain structure / elements / abstract (layered) model with diagram (CO1) [M1]
5. Consensus problem / Byzantine generals / asynchronous Byzantine agreement (CO1) [M2]
6. Hash function properties + digital signature scheme; how crypto stops attacks (CO3) [M5]
7. Merkle tree + double spending + forks (CO4) [M6]
8. Bitcoin transactions + wallets + mining difficulty (CO4) [M6]
9. ZKP + zk-SNARK + Zcash (CO6) [M9]
10. Applications: IoT / medical records / DNS + limitations/future (CO6) [M10]
11. Garay model + consistency/liveness/fairness [M3]
12. Sidechain [M8] · Q1 2-markers: public vs private, genesis block, nonce, 51% attack, coinbase, gas, orphan block, halving

## Mega-topics (10): P0 = must, P1 = after all P0
| # | Mega-topic | Unit | Covers (syllabus words) | Predicted questions (CO + flip) | Src | Hr | Pri | Status | Conf |
|---|---|---|---|---|---|---|---|---|---|
| M1 | **BC basics + structure + layered/abstract model** | U1 (+all) | block, hash chain, genesis, P2P vs centralized, immutability, types (public/private/consortium/hybrid), block header, **layered architecture model (7 layers) → concise abstract model (4)**, limitations | 🔥🔥🔥 "Explain elements/architecture with neat diagram" · 🔥🔥 public vs private · "abstract model" (CO1) · all the 2-markers | [N] | 1.25 | P0 | ⬜ | 0 |
| M2 | **Consensus problem + Byzantine agreement** | U1 | consensus def + objectives, Byzantine generals (3 vs 4 generals, n ≥ 3f+1), synchronous vs asynchronous, FLP impossibility, LSP, PBFT 3 phases, 51% (Nakamoto) vs 66% (BFT), competing chains/longest chain | 🔥🔥 "distributed consensus" · "Lamport-Shostak-Pease BFT" · "consensus problem / asynchronous Byzantine agreement" (CO1) | [N] + [B] async/FLP | 1.25 | P0 | ⬜ | 0 |
| M3 | **Garay model + RLA + PoW as random oracle + consistency/liveness/fairness** | U1 | backbone protocol, the G/H/T formula, **common prefix (consistency), chain quality (fairness), chain growth (liveness)**, random oracle model | "Explain the Garay model" · "Formal treatment of consistency, liveness, fairness" | [N] formula + [B] | 1.25 | P0 (Garay + 3 properties) / RLA = 2-mark only | ⬜ | 0 |
| M4 | **PoW vs PoS vs Hybrid** (+ PoB, PoET flips) | U1 | PoW (Hashcash, nonce, target, difficulty), PoS (stake, coin-age, nothing-at-stake), hybrid (Decred, Horizen, Casper), 51%/selfish/eclipse attacks | **"Differentiate PoW and PoS" (CO2, near certain)** · hybrid 7m | [N] good | 1 | P0 | ⬜ | 0 |
| M5 | **Crypto basics: hashing, signatures, encryption** | U2 | hash properties (collision resistance, hiding, puzzle friendliness + one-way, deterministic, avalanche), SHA-256, hash pointer; digital signature (keygen/sign/verify, ECDSA); symmetric vs asymmetric; **how each stops attacks**; flip: blind signature, multisig | 🔥🔥 "hash function + properties" · "working of digital signature" · "asymmetric crypto in BC" · "Benefits of crypto basics for crypto-currency against attacks" (CO3) · "Explain digital signature scheme" · sym vs asym | [N] + [B] | 1.25 | P0 | ⬜ | 0 |
| M6 | **Bitcoin mechanics** | U3 | 🔥🔥 transactions (inputs/outputs, UTXO, coinbase, **Bitcoin script** P2PKH), 🔥 wallets (hot/cold, software/hardware/paper, HD), Merkle tree, mining hardness (nonce/target/10^-23 maths, difficulty every 2016 blocks), halving, wallets (hot/cold, keys, HD), transaction verifiability (scripts, SPV), anonymity (pseudonymity, linking, mixing), forks (soft/hard/orphan), double spending + 6 confirmations, **mathematical analysis** (attacker catch-up probability) | 🔥🔥 "Explain Bitcoin transactions / script" · 🔥 Merkle 7m · 🔥 double spending · wallet types · "Analyze properties of Bitcoin" (CO4) · forks · mining difficulty | [N] good + [B] | 2.25 | P0 | ⬜ | 0 |
| M7 | **Ethereum + EVM + wallets** | U4 | Ethereum vs Bitcoin, accounts (EOA vs contract), gas, **EVM (stack machine, bytecode, opcodes, sandbox, deterministic) + benefits**, **EVM memory parts (stack, memory, storage, calldata)**, Solidity/ABI/bytecode/modifiers, Ethereum block header, Ethereum wallets (MetaMask, hardware, multisig) | **"Explain EVM and its benefits" (CO5, near certain)** · "accounts and their types" · "parts of EVM memory" · Bitcoin vs Ethereum table | [N] Solidity + [B] | 1.25 | P0 | ⬜ | 0 |
| M8 | **Smart contracts + attacks + sidechain** | U4 | 🔥🔥🔥 smart contract def, characteristics, working (milk-truck example [N]), Ricardian contract, DAO; attacks: reentrancy (The DAO hack), integer overflow, front-running, tx.origin, DoS/gas limit, unchecked call, timestamp dependence + fixes; sidechain + two-way peg (Liquid, Polygon) | 🔥🔥🔥 "characteristics / working of smart contracts" (5 universities) · "attacks on smart contracts" 7m · "Ricardian + DAO" · sidechain 7m | [N] example + [B] | 1.5 | P0 (sidechain at outline level) | ⬜ | 0 |
| M9 | **ZKP + zk-SNARK + Zcash** | U5 | ZKP (completeness, soundness, zero-knowledge; cave example), interactive vs non-interactive, zk-SNARK (succinct, non-interactive, argument of knowledge; trusted setup), Zcash (shielded vs transparent, z-addr/t-addr) | "Explain ZKP / zk-SNARK" (CO6) · "Zcash" | [B] + thin [N] | 1.25 | P0 | ⬜ | 0 |
| M10 | **Applications + future** | U5 | IoT, medical record management, DNS (Namecoin, ENS), supply chain, finance/KYC/cross-border, "revolutionizing traditional business network"; future + challenges (scalability, storage, energy, regulation) | 🔥🔥 "limitations and applications" · "revolutionizing business network" · "applications in IoT / healthcare / DNS" (CO6) | [N] healthcare/supply/finance + [B] | 1 | P0-lite (one framework + table) | ⬜ | 0 |

Total ≈ 13 hr. If time runs short: M3 at Garay-formula + 3-properties level, sidechain at outline level, RLA as a 2-marker only. **Don't cut M1/M6/M8**: they carry the most PYQ heat. **Never skip a whole unit.**

## Day plan (compressed 21 Dec: the 20 Dec teaching slot went to planning + PYQ analysis)
| When | What | Goal |
|---|---|---|
| 21 Dec morning (~3h) | M1 → M4 → M2 | U1 core |
| 21 Dec afternoon/evening (~4h) | M5 → **U2 done** · M6 → **U3 done** | |
| 22 Dec morning (~3.5h) | M8 (🔥🔥🔥) → M7 → **U4 done** | |
| 22 Dec afternoon (~3h) | M9 + M10 → **U5 done** · M3 (Garay + 3 properties) → **U1 done** | **syllabus done** |
| 22 Dec night (~2h) | Q1 2-mark bank + **Mock round 1** (10 Qs, rule 11) | |
| 23 Dec morning (~2h) | Mock round 2 → answer skeletons only | exam 2 PM |

## Exam-day triage (draft, finalize 22 Dec night)
- Unit I: PoW vs PoS table + Byzantine generals diagram = safest. Garay only if the formula + 3 properties are solid
- Unit II/III: Merkle tree + hash properties + double spending are diagram-heavy, so easy marks
- Unit IV: EVM diagram + Bitcoin vs Ethereum table; attacks list as a fallback
- Unit V: ZKP cave example + zk-SNARK expansion + Zcash; applications are common sense
- Answer formula: 1-line definition → diagram/table → bold headings + 1 simple line + example → 1-line conclusion. **Fill tables with values, not just headers** (Cyber mock lesson)

## Answer skeletons

### M1 Basics + structure + types + architecture (taught 21 Dec)
- Def [N, IBM]: *shared, distributed ledger that records transactions and tracks assets in a network* · short [N]: *distributed immutable ledger, completely transparent* · 4 words "DIL Transparent": Distributed, Immutable, Ledger, Transparent
- Block = header + transactions [N]. Simple view: Data | Prev hash | Hash. Header 6 fields "Papa Mummy Very Tired, Need Dinner" = Prev hash, Merkle root, Version, Timestamp, Nonce, Difficulty [N]. Genesis = block 0, prev hash 000… [N]
- Immutability: change block C → C's hash changes → D's prev-hash mismatch → whole chain after C breaks (avalanche) → network rejects [N]
- Centralized (server–client, single point of failure) vs P2P (all peers equal, every peer has a copy) [N]
- Types: public / private / consortium / hybrid table (who joins, who validates, speed, control, example) [N + B examples]
- Generic elements [B]: "Ajay Tea Banata, Pinky Samosa, Vicky Sandwich, Neha Shake" = Addresses, Transaction, Block, P2P network, Scripting language, Virtual machine, State machine, Nodes, Smart contracts
- Layered model 7 [N]: "Aaj Tak Sabse Dhamaal Dance Party India" = Application, Tools & libraries, Security, Distributed ledger, Data mgmt, Programming tools (side), Infrastructure → concise abstract model 4 "Aaj Exam Diya, Chill" = Application, Execution engine, Data model, Consensus (+ workload table)
- Limitations: storage costly + scalability [N]; energy, irreversible, 51% risk, regulation, interoperability [B]

## Mistakes / weak spots
_(from quizzes/mocks)_

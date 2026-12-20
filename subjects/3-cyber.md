# Cyber Security Threats: PEC-IV-IOT-701 (paper 11712), exam Fri 19 Dec, 2–5 PM: ✅ EXAM DONE

> Final state: M1–M9 taught, M10 (Q7a layered spec, Q8b, Q9a/b, Q1g) not taught. Mock R1 27/50; R2 not attempted. **Paper: Meet says "theek gaya" (20 Dec). Exact questions not shared.**

## Exam pattern (confirmed: pre-univ 27 Nov 2026, `sources/cyber-preuniv-2026.txt`)
3 hr, 70 marks. **Q1 compulsory (7×2) + one from each Section A/B/C/D** (14 each, always 2×7, a + b).
Section = Unit: **A = U1 · B = U2 · C = U3 · D = U4**. So **no unit can be skipped**. Inside a section you choose Q2 or Q3, so in each unit you can bet on one question while keeping the other at outline level.
Q1 = one 2-marker from every unit (a = U1, b/e = U2, c/f = U3, d/g = U4).
Question verbs are "analyze / construct / formulate / design": answers are **frameworks + diagrams + tables**, not just definitions.

## Sources
- **Syllabus (official, pasted by Meet 17 Dec):** `sources/cyber-syllabus.txt`
- **Pre-univ 2026:** `sources/cyber-preuniv-2026.txt` (only paper signal; no uni PYQ yet)
- Drive folder "Cyber Security Threats" (from a friend): https://drive.google.com/drive/folders/10j9AEwRo2Nds74_BLIeDTbA6tYhjPqbt
  - `CYBER SECURITY (R18A0521).pdf` = MRCET notes, **another university's syllabus** (JNTUH), only Units I–III present → local `sources/cyber-notes-mrcet.txt` (U1: 137–596 · forensics: 711–906 · mobile: 907–end, not in our syllabus)
  - `CYBER SECURITY.pdf` is the same byte size as R18A0521, so probably a duplicate (not read)
  - `ncta-2022-intro-e.pdf` (Canada Cyber Centre): threat actors + motivations, threat surface, targets, impacts, glossary (malware types, DoS, spoofing, phishing, PITM, web exploits). Drive id `1wy3yI4oGdQn1-TVaEFqyclIBCmS6bf8R` (re-read from Drive, not saved locally)
  - `Lesson 1.7 Introduction to Cyber Threats.pdf` (UN slides): actors, malware types, social engineering (phishing/spear/whaling/baiting/telephone). Drive id `1B_rA3O4CFZxWJ65E5U9zuCrFCVFcREBe`

## Notes coverage vs syllabus (honest)
| Unit | In the notes? | Teach from |
|---|---|---|
| U1 Threats + network threats | 🟢 good: MRCET U1 (vuln/threat, assets, motives, active/passive, malware, session hijack, DNS spoof, backdoor, bots) + NCTA + UN slides | mostly [N] |
| U2 Threat management | 🔴 only forensics lifecycle (MRCET 777–798) | [B]/[GFG] for risk assessment, correlation, vuln tools, threat modeling (STRIDE/DREAD), InfoSec planning |
| U3 Security elements | 🟠 thin: firewall policy + intrusion prevention policy (MRCET 549–595), "layers of security", biometric mention | [B]/[GFG] for auth types, certification, monitoring/audit, IDS, logs, honeypots |
| U4 Access control / trusted / human | 🔴 nothing | [B]/[GFG] fully (DAC/MAC/RBAC, Bell-LaPadula, Biba, TCB, reference monitor, physical security, awareness, policies) |

→ Overall about 35% [N] and 65% [B]/[GFG]. The notes aren't our syllabus, so U2–U4 get taught as textbook-standard answers.

## PYQ + flip rule
Only the pre-univ paper is available. In IES the pre-univ was the uni paper reworded, so **prep every pre-univ question** + its flip (the sibling syllabus topic that wasn't asked).

## Mega-topics (10). P0 = must (core of each section), P1 = do after all P0
| # | Mega-topic | Unit | Covers (syllabus words) | Pre-univ asked | Flip prediction (also prep) | Src | Time | Pri | Status | Conf |
|---|---|---|---|---|---|---|---|---|---|---|
| M1 | Threat basics | U1 | security threat def, **sources** (internal/external, structured/unstructured, natural), **motives**, target assets & vulnerabilities, consequences | Q1a sources+motives, Q2a assets/vuln → consequences | **intruders & hackers types, insider threats, cyber crimes** | [N] | 0.75h | P0 | 🟡 taught 17 Dec | 1 |
| M2 | Malware + email/web threats | U1 | virus, worm, trojan (lifecycle + propagation), spam, adware, spyware, covert channels, backdoors, bots; email threats vs web threats | Q2b email vs web, Q3a worm/virus/trojan | **spam/adware/spyware, backdoor, bots/botnet, covert channel** (2m) | [N] | 1h | P0 | 🟡 taught 18 Dec | 1 |
| M3 | Network threats | U1 | active vs passive; interception, interference (interruption), impersonation; IP spoofing, ARP spoofing, session hijacking; sabotage, internal, environmental, server threats | Q3b active/passive → confidentiality | **IP vs ARP spoofing, session hijacking (7m), threats to server security, environmental threats** | [N]+[B] | 0.75h | P0 | 🟡 taught 18 Dec | 1 |
| M4 | Risk assessment + correlation + forensics | U2 | risk = threat × vulnerability × impact, steps, risk matrix; threat correlation (SIEM); forensic analysis stages | Q4a framework, Q1e forensic stages | **forensic analysis 7m**, risk assessment steps alone | [B] + forensics [N] | 1h | P0 | 🟡 taught 18 Dec | 1 |
| M5 | Vulnerability assessment + threat awareness | U2 | vulnerability sources, assessment methodology, tools (Nessus, OpenVAS, Nmap, Nikto, Wireshark, Burp, Metasploit), awareness sources (CVE/NVD, CERT-In, vendor advisories, threat-intel feeds) | Q1b tools, Q5a methodology | **vulnerability sources (7m)**, tools compare table | [B]/[GFG] | 0.75h | P0 | 🟡 taught 18 Dec | 1 |
| M6 | Threat ID → analysis → modeling + InfoSec planning | U2 | threat identification, analysis, modeling (STRIDE, DREAD, attack tree, DFD), model for information security planning (policy → standards → controls, PDCA) | Q4b, Q5b | **STRIDE as standalone 7m**, InfoSec planning model diagram | [B] | 1h | P0 | 🟡 taught 18 Dec | 1 |
| M7 | Authentication + authorization | U3 | types (know/have/are + MFA), biometric + token design, policies (password, lockout, least privilege), techniques (passwords, OTP, Kerberos, certificates/PKI, SSO), authZ models | Q1c importance, Q6a biometric+token design | **auth types/techniques 7m, password policy**, authN vs authZ table | [B] | 1h | P0 | 🟡 taught 18 Dec | 1 |
| M8 | Firewall, IDS, logs, honeypots, monitoring & auditing, certification | U3 | firewall types, IDS (NIDS/HIDS, signature/anomaly), log files, honeypots (low/high), monitoring + auditing tools, security certification (C&A, ISO 27001, Common Criteria) | Q1f firewall+honeypot, Q6b monitoring/audit, Q7b logs+IDS → certification | **firewall types 7m, IDS types 7m, honeypot types** | [N] thin + [B] | 1.25h | P0 | 🟡 taught 18 Dec | 1 |
| M9 | Access control + trusted computing + MLS + security models | U4 | DAC/MAC/RBAC, MLS (levels, labels), Bell-LaPadula, Biba, Clark-Wilson, Chinese Wall; trusted systems, TCB, reference monitor, TPM | Q1d models, Q8a | **BLP vs Biba 7m, trusted systems / TCB, DAC vs MAC vs RBAC** | [B] | 1.25h | P0 | 🟡 taught 19 Dec | 1 |
| M10 | Security requirements + policies + software/human/physical | U3+U4 | layered (defense-in-depth) requirements spec, policies & procedures; software security issues (buffer overflow, input validation, SQLi/XSS); physical & infrastructure security (+ business continuity); human factors, awareness, training; email & internet use policies | Q7a, Q8b, Q9a, Q9b, Q1g | **software security issues alone (7m), awareness program design** | [N] small + [B] | 1.25h | P1 (writeable from common sense + one framework each) | ⬜ | 0 |

Total ≈ 10 hr. If short on time: cut M10 depth (keep 1 framework per question) and M6 PDCA detail. Never skip a whole unit (sections are compulsory).

## Day plan (crash mode, README rules 8–10)
| When | What |
|---|---|
| 17 Dec night (~1.5h) | M1 + M2 → U1 core |
| 18 Dec morning (~3h) | M3 → **U1 done** · M4 + M5 |
| 18 Dec afternoon (~3h) | M6 → **U2 done** · M7 + M8 → **U3 done** |
| 18 Dec evening (~2.5h) | M9 + M10 → **U4 done** |
| 18 Dec night (~1h) | Q1 2-mark bank (all 4 units) + pre-univ outline mock (5 min per question) |
| 19 Dec morning (~2h) | answer skeletons only, then exam 2 PM |

## Exam-day triage (draft, finalize 18 Dec night)
- Section A: Q2 (threat basics + email/web) is easier to write than Q3 if notes are fresh; Q3 if malware + active/passive clicked
- Section B: Q4 and Q5 overlap heavily (risk/vuln/threat modeling): one framework diagram serves both
- Section C: Q6 (auth design + monitoring) vs Q7 (layered spec + logs/IDS): pick whichever has the firewall/IDS diagram ready
- Section D: Q8 if BLP/Biba/TCB are solid; else Q9 (physical + policies are common sense)
- Answer formula: 1-line definition → diagram/table → bold headings + 1 simple line + example → 1-line conclusion

## Answer skeletons

### M1 Threat basics (taught 17 Dec night)
- Chain: THREAT → exploits → VULNERABILITY → in → ASSET → CONSEQUENCE (loss of C/I/A). Risk = threat probability × potential loss [N]; Risk = T × V × asset value [B]
- Defs [N]: threat = circumstance/event that can harm an asset via C/I/A · vulnerability = gap/weakness that makes threat possible · attack = threat carried out · asset = valuable data/device/component
- Q1a sources: tree Human (internal/external) vs Non-human (natural/technical) + intentional vs accidental [N] + structured vs unstructured [B]. Motives "PES" = Political, Economic, Socio-cultural [N]. Actors "Nation Criminals Hack Through Thrill Inside" (NCTA)
- Q2a: assets "DIFO" (Devices, Information, Financial, Opinions) · vuln categories Corrupted/Leaky/Unavailable = I/C/A [N] · vuln types "THPP" [B] · 5-row asset|vuln|threat|consequence|CIA table · consequences "Fat Old Rats Love Pizza Slices" (Financial, Operational, Reputational, Legal, Privacy, Safety) · enterprise points: crown jewels, severity → likelihood, lateral movement/threat surface, third-party trust
- Flips: intruders "MMC" Masquerader/Misfeasor/Clandestine [B] · hats white/black/grey/script kiddie/hacktivist · insider [N] types "MNC" Malicious/Negligent/Compromised + prevention · cyber crime vs warfare vs terrorism vs espionage table [N]

### M2 Malware + email vs web (taught 18 Dec)
- Defs [N]: malware · virus (needs host, self-replicates) · worm (no host, spreads over network alone) · trojan (disguised, cannot replicate)
- Q3a: virus lifecycle "DPTE" Dormant→Propagation→Triggering→Execution [B] · worm loop scan→exploit→copy→execute, S-curve spread [B] · trojan disguise→user installs→payload→remote control · 7-row virus|worm|trojan table (host? replicates? spreads by, human action, damage, speed, example Melissa/Code Red/Back Orifice [N]) · network angle + defence (patch, AV, firewall, segmentation, training) · logic bomb flip [N]
- Q2b: email "PSSWAB" (Phishing, Spear, Spoofing/spam, Whaling, Attachments, BEC) · web "DIPS-WFT" (Drive-by, Injection, Pharming/DNS spoof, Session hijack, Watering hole, Formjacking, Typo-squatting) · 6-row compare table (channel, mode, targeting, weapon, examples, mitigation) · link: phishing email → malicious site diagram · conclusion: email attacks human, web attacks software
- Flips table: spam, adware, spyware, backdoor, bot/botnet, covert channel (storage vs timing [B]), ransomware, rootkit

### M3 Network threats (taught 18 Dec) → U1 done
- Defs [N]: passive = uses info without affecting resources; active = alters resources/operation. Passive hard to detect → prevent (encryption); active hard to prevent → detect + recover
- Q3b: 4-box diagram normal / interception / interference / impersonation · interception = eavesdropping + traffic analysis [N] → direct C loss, undetected · interference = interruption (DoS/DDoS), modification, replay [N] → A/I, indirect C loss (redirect, distraction) · impersonation = masquerade via stolen creds/session/spoofing [N] → full C loss · 6-col summary table with countermeasures (TLS/VPN; firewall/IDS, MACs, timestamps; MFA, certificates) · active vs passive table
- Flips [B]: IP spoofing (forged src IP, L3, ingress filtering/IPsec) vs ARP spoofing (fake IP→MAC, L2, LAN MITM, DAI/static ARP) table · session hijacking steps + types + defence (HTTPS, HttpOnly/Secure, regenerate ID, timeout) [N+B] · sabotage · environmental (fire/flood/power → UPS, HVAC, DR site) · server threats "DUMB-WP" (DoS, Unpatched, Misconfig, Brute force, Web app, Physical/privilege) + hardening

### M4 Risk assessment + correlation + forensics (taught 18 Dec)
- Defs: risk = threat prob × loss [N] = L × I [B] · risk assessment [B] · threat correlation = linking events from many sources to detect one real attack [B] · digital forensics = preservation, identification, extraction, documentation of evidence for court [N]
- Q4a [B]: big framework diagram (risk assessment box → threat correlation box → prioritize → treat → monitor) · 9 steps "All Thieves Visit Lonely Indian Restaurants, Pay Tips, Move" (Assets, Threats, Vulns, Likelihood, Impact, Risk rating, Prioritize, Treat, Monitor) · 3×3 risk matrix · correlation: sources (firewall, IDS, logs, AV, threat intel), SIEM (Splunk, QRadar), rule/statistical/intel-based, raises likelihood of matching risks + cuts false positives · treatment "MATA" Mitigate/Avoid/Transfer/Accept · example asset table with correlated evidence column
- Q1e [N]: lifecycle "CEAR" Collection → Examination → Analysis → Reporting (alt explanations, audience, actionable info) + chain of custody [B] + forensic image + hash [B]. 7m extras: Identification→Preservation→... [B], need [N], email approaches (6) "Har Baar Sab Naye Software Seekho" + tools eMailTrackerPro/MiTec/OST-PST/EmailTracer [N], challenges technical/legal/resource [N]

### M5 Vulnerability assessment + tools + awareness (taught 18 Dec, all [B])
- Defs: vuln assessment = find/classify/prioritize weaknesses without exploiting · threat awareness = staying informed via internal + external intel · CVE = public ID per vuln · CVSS 0–10 (Low <4, Med 4–6.9, High 7–8.9, Critical 9+)
- Q1b tools "No One Questions Nerdy Boys With Metal": Nessus, OpenVAS, Qualys, Nmap/Nikto, Burp/ZAP, Wireshark, Metasploit (type + use table)
- Q5a: 4-phase cycle diagram "PGSF" Prepare → Gather (threat awareness) → Scan & Analyze → Fix, loop · 9 steps (scope, asset discovery, threat intel, scan, verify/false +ves, rate CVSS × asset value × active exploitation, report, remediate, rescan) · sources table: CVE/NVD, CERT-In/CISA KEV, vendor advisories, intel feeds/MITRE ATT&CK, ISAC/OWASP, internal SIEM/logs/incidents · why integrate: completeness, prioritization (exploited CVSS 7 before unused CVSS 9), fewer false +ves, fast on new threats
- Flips: vuln sources "Sab Cheezein Update Do, Warna Hacker Pakad lega Turant" (Software bugs, Config, Unpatched, Design, Weak auth, Human, Physical, Third-party + zero-day) · VA vs pen testing table

### M6 Threat ID/analysis/modeling + InfoSec planning (taught 18 Dec, all [B]) → U2 done
- Defs: identification = list threats · analysis = likelihood/impact/path → rank · modeling = structured process: represent system, find threats, rate, plan countermeasures (at design) · InfoSec plan = documented policies + controls + actions from risks
- Tools: STRIDE table (Spoofing/authN, Tampering/integrity, Repudiation/non-repudiation, Info disclosure/C, DoS/A, Elevation/authZ + control) · DREAD (Damage, Reproducibility, Exploitability, Affected users, Discoverability, 1–10 avg) · attack tree (goal root, AND/OR) · DFD + trust boundaries
- Q5b: 8-step structure (assets → architecture → decompose DFD → STRIDE → document → DREAD → map threat→control→policy → review loop) + alignment table threat|DREAD|control|policy + why it helps (prioritized, traceable budget, design-time, living doc)
- Q4b: chain ID → analysis → modeling → plan diagram · role of each + "without it" line · qualitative vs quantitative SLE = AV × EF, ALE = SLE × ARO (₹10L, 50%, 0.1 → ₹50k/yr) · plan outputs (policies, controls, budget, IR/DR/BC, training) · evaluate pros + limits
- Planning model: policy → standards → guidelines → procedures pyramid · EISP/ISSP/SysSP · SecSDLC "I Am Laying Pipes In Mumbai" (Investigation, Analysis, Logical, Physical, Implementation, Maintenance) · PDCA, defense in depth, IR + DR + BC

### M7 Authentication + authorization (taught 18 Dec, [B]; biometric mention [N] line 197)
- Defs: AuthN = verify identity · AuthZ = decide what an authenticated user may do · MFA = 2+ different factor types · AAA chain identification → authN → authZ → accounting
- AuthN vs AuthZ table (question, order, based on, visible, example, techniques)
- Factors "Know–Have–Are" (+ location, behaviour) table with weakness · techniques "People Only Keep Clean Socks" (Passwords, OTP/tokens/TOTP, Kerberos/KDC tickets, Certificates/PKI/smart card, SSO/SAML/OAuth) · authZ: ACL, RBAC, least privilege, OAuth
- Q1c: importance (stop unauthorized access, least privilege, C/I/A, accountability, compliance) · policies "PLAMR" (Password, Lockout, Access/least privilege/SoD, MFA, Review/offboarding/timeout)
- Q6a: big diagram user → IdP (PIN + biometric + token) → risk check → short-lived access token with role → apps → audit · components: enrollment (encrypted template), PIN hash, biometric + liveness, TOTP/smart card/FIDO2, adaptive check, JWT/OAuth + RBAC, session expiry/re-auth, recovery/revoke, audit → SIEM · FAR/FRR/CER · attack|stopped-by table · challenges (cost, biometric privacy, usability)

### M8 Firewall/IDS/logs/honeypots/monitoring/certification (taught 18 Dec; firewall + IPS policy [N] 549–596, rest [B]) → U3 done
- Bank analogy: firewall = guard, IDS = CCTV alarm (IPS blocks), logs = register, honeypot = fake tijori, audit = inspector → certificate. Network diagram Internet → FW → DMZ (web, honeypot) → FW → LAN, NIDS/HIDS → SIEM → audit
- Defs: firewall (blocks unauthorized [N]), IDS/IPS, log file, honeypot, monitoring (continuous), auditing (periodic), certification (formal evaluation vs standard) vs accreditation (management approval)
- Firewall types "People Should Always Check Next" (Packet filter L3/4, Stateful, Application proxy L7, Circuit-level L5, NGFW) + limits · IDS components (sensor, analyzer, console) · NIDS vs HIDS (Snort/Suricata vs OSSEC/Tripwire) · signature vs anomaly · TP/FP/FN · IDS vs IPS · honeypot low/high interaction, production/research, honeynet, zero false positives
- Q1f: firewall = first line, filters + logs show attempts; honeypot = lure, early warning, records methods
- Q6b: monitoring vs auditing table · tools "Some Indians Love Fresh Vada" (SIEM, IDS/IPS, Log tools, File integrity, Vuln/config scanners) table · anomaly via baseline + example impossible travel · compliance: ISO 27001, PCI DSS, HIPAA, IT Act, CERT-In 2022 (6 hr reporting, 180-day logs) · assess pros + limits (alert fatigue, cost, encryption, log tampering, privacy)
- Q7b: log types "SAFE-ID" · lifecycle generate → collect → protect → analyze → retain → report · contribution table (proof, accountability, IR, continuous compliance, improvement) · proactive points · ISO 27001, Common Criteria EAL1–7, PCI DSS, SOC 2 · certification → accreditation → continuous monitoring

### M9 Access control + trusted computing + MLS + models (taught 19 Dec morning, all [B])
- Defs: access control (subject/operation/object) · MLS · security model · trusted system · TCB (all h/w + s/w + firmware enforcing policy) · reference monitor (checks every access)
- DAC vs MAC vs RBAC table · access matrix → ACL (column, object) vs capability list (row, subject)
- Q1d models "Bina Bijli Chai Chhodo": BLP (C: no read up, no write down) · Biba (I: no read down, no write up) · Clark-Wilson (CDI/TP/access triple, SoD) · Chinese Wall (conflict of interest) + Lattice, HRU, Graham-Denning
- BLP vs Biba ladder diagram + table · "Upar mat padho, neeche mat likho" = BLP
- Trusted computing: reference monitor "CIV" (Complete mediation, Isolation, Verifiability), security kernel, TCB diagram · TPM (secure/measured boot, remote attestation, sealed storage, key storage) · TCSEC D/C1/C2/B1/B2/B3/A1 → Common Criteria EAL1–7
- Q8a: MLS levels + categories + label dominance example · access control role (MAC needed, DAC fails to trojans, BLP, Biba, need-to-know, audit) · trusted computing role (reference monitor, small TCB, TPM, trusted path, evaluation) · goal|access control|trusted computing table · challenges (covert channels, rigid, cost)

## Mistakes / weak spots
- **Mock R1 (19 Dec): 27/50**. Q1 1.5 · Q2 4.5 · Q3 3 · Q4 1 · Q5 5.5 · Q6 1.5 · Q7 3.5 · Q8 1.5 · Q9 1.5 · Q10 3.5
- Pattern: 7m answers list table *headers* without values, no diagrams/examples/conclusion → marks lost. 2m answers too long (write 4–6 lines)
- Doesn't answer the asked part: Q3 "effect on confidentiality" never written; Q7 structure steps missing
- Facts wrong: STRIDE R = **Repudiation** (not reputation) · DREAD = Damage, Reproducibility, Exploitability, **Affected users**, **Discoverability** (5 separate) · IP spoofing defence = *don't rely on IP alone*, **use** encryption + authentication (IPsec) · hacktivist skill = **low** · insider = high *access*, not skill · nation-state not "ethical"
- Missing names: motives PES (Political/Economic/Socio-cultural) · Nessus/OpenVAS · SIEM tool (Splunk/QRadar) · examples Melissa/Code Red/Back Orifice · forensics 4 stages per notes = Collection, Examination, Analysis, Reporting + chain of custody
- Firewall: application gateway vs circuit-level **swapped**. App gateway (L7 proxy) reads the full content; circuit-level (L5) checks only the TCP handshake, NOT content. NGFW = stateful + app awareness + IPS + user identity. Missing: NIDS vs HIDS difference, signature vs anomaly, honeypot types + why it works, placement diagram

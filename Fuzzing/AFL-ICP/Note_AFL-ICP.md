# Paper Summary: AFL-ICP

**Paper:** *AFL-ICP: Enhancing Industrial Control Protocol Reliability via Specification-Guided Fuzzing*
**Authors:** Jiaying Meng, Xuewei Feng, Qi Li, Min Liu, Ke Xu (Zhongguancun Lab, Tsinghua University, ICT-CAS)
**Venue:** arXiv preprint 2605.04760v1, May 2026 (not peer-reviewed yet)
**Code:** https://github.com/susu3/AFL-ICP

## Table of Contents

- [What problem does it solve?](#what-problem-does-it-solve)
- [How does it work?](#how-does-it-work)
- [Results](#results)
- [Can it be improved?](#can-it-be-improved)
- [What can be applied to ECHONET Lite](#what-can-be-applied-to-echonet-lite)
- [Conclusion](#conclusion)

---

## What problem does it solve?

Industrial Control Protocols (Modbus TCP, EtherNet/IP, IEC 104, SLMP) are often binary, stateful and badly documented for tools: the spec is a huge PDF (EtherNet/IP is 1,444 pages) with key information in tables and diagrams. The authors call the root cause **specification blindness**, which shows up on two sides:

- **Input side.** Mutation fuzzers (AFLNet) infer the protocol only from captured traffic, so they miss "dark" states that the spec defines but the traffic never shows. They also waste time mutating packets until one passes the first validation check.
- **Output side.** The only oracle is a crash or hang (sanitizers). A server that answers *wrongly* without crashing (wrong status code, accepts an invalid packet, loses data) is never reported.

On top of that, extending a fuzzer to a new protocol costs a lot of manual work: write the message parser, the state extractor and the seed corpus by hand.

Why not just ask an LLM? Their preliminary tests show that raw specs overflow the context window and cause hallucination (C1), and zero-shot output is verbose and inconsistent, so it can't plug into a fuzzer (C2).

## How does it work?

Built on AFLNet (about 6,000 lines of C and Python). **LLMs are used only offline (before) and after the campaign, never inside the fuzzing loop**, so fuzzing speed is unchanged.

**Phase I: offline preparation**

1. **Specification formalization** (5 stages): split the spec at structural anchors (chapters/sections) instead of fixed token windows; rebuild layout with OCR (Mistral) and describe figures with a vision LLM (GPT-4o); filter out irrelevant text (keywords like *frame*, *message*, *encapsulation*); synthesize a **universal protocol schema**; and run an **adversarial consistency check** where the LLM cross-checks its own output against the source text and regenerates when it finds errors.
2. The **universal schema** has three parts: a **JSON Schema** for message layout (fields, types, ranges, endianness), a **Mermaid state machine** for client-side state transitions, and a **structured Markdown** note for conditional rules (e.g. a field present only when a flag is set).
3. **Protocol adaptation:** a coding agent (Claude Code) writes the two functions AFLNet needs, one that finds message boundaries and one that extracts the state ID from responses. A code-review agent and an integration-test agent loop until it compiles and parses valid seeds. Key trick: the **function code is used as the state ID** (for SLMP, command plus sub-command), because in these protocols the operation type carries the session state.
4. **Seed synthesis**, in two stages: first *diversity* (many LLM queries using schema + filtered spec, optional captured traffic as few-shot), then *quality* (`afl-tmin` removes redundant or invalid seeds). Seeds are made at message level and at sequence level, where the LLM first walks a valid path in the state machine and then fills in the fields.

**Phase II: fuzzing.** Plain AFLNet loop.

**Phase III: bug reasoning**
- Memory bugs: ASAN, replayed with AFLNet-replay.
- **Specification-conformance oracle:** during fuzzing, record (request, response) pairs when a new path appears, plus a **random sample** of the other test cases (logic bugs often happen on already-covered paths). After the campaign, the LLM checks each pair against the spec and must **cite the violated clause**. Findings are then manually replayed, matched to a spec clause and reported.

## Results

Four protocols, seven implementations (libmodbus, libplctag, OpenER, EIPScanner, FreyrSCADA, IEC104, libslmp2). Baselines: AFLNet and ChatAFL, both given the **same coding-agent-generated adapter** so the difference comes from the strategy. 24 h × 5 runs.

| Metric | vs AFLNet | vs ChatAFL |
|---|---|---|
| States | +46.15% | +53.29% |
| State transitions | +64.41% | +64.42% |
| Line coverage | +12.69% | +12.36% |
| Branch coverage | +13.62% | +12.13% |
| Unique crash sequences | 87 vs 49 | 87 vs 38 |

- The biggest gain is on the **closed-source FreyrSCADA** (+196% states): valid handshake seeds from the spec skip the "initial handshake barrier".
- **24 new vulnerabilities, 16 of them semantic or logic bugs** (e.g. a Modbus server processing packets with an invalid protocol ID instead of dropping them; a server that treats a TCP stream as separate messages and discards later frames). Some were acknowledged by vendors.
- **Ablation:** LLM seeds with no spec (A2) fluctuate and can even **hurt** (hallucinated invalid seeds broke libslmp2); seeds from plain PDF-to-text (A3) are unstable because of conflicting constraints; only structured formalization (A4) is consistently best.
- ChatAFL sometimes does worse than AFLNet, because a general LLM doesn't know ICP details and misguides state exploration.

## Can it be improved?

- **Code coverage gains are modest** (about 12–13%). The strong numbers are in states and transitions, and several targets saturate (libplctag, libslmp2 stay at 1 state), so the harness limits the result more than the fuzzer.
- **The semantic oracle is not measured as a classifier.** There is no precision/recall or false-positive rate for the LLM checker, only manual validation of what was reported. Spec ambiguity may turn a design choice into a "bug", and nothing tells how many real deviations were missed.
- **Post-hoc and sampled.** Checking only after the campaign means the oracle can't guide the fuzzer, and random sampling can miss rare violations.
- **Evaluation details:** "outliers excluded" from 5 runs needs a clearer rule; the ablation is incremental, so it doesn't isolate the five formalization stages or the adversarial check; Polar and other ICS fuzzers were not compared because their code isn't public.
- **Fairness cuts both ways.** The shared adapter is fair, but ChatAFL is designed for protocols the LLM already knows, so ICPs favor a spec-fed approach by construction.
- **Only TCP-based protocols, and "function code = state"** is a heuristic that only fits operation-centric protocols.
- **Cost and reproducibility:** three closed models (GPT-4o, Claude Code, Gemini 2.5 Pro). The "model-agnostic" claim is not tested.
- **Heavy for a spec that is already structured.** The OCR, vision and layout pipeline exists because the specs are PDFs.

## What can be applied to ECHONET Lite

1. **Use the spec as ground truth for both input and output.** This is the main idea. ECHONET Lite already has a machine-readable device spec (EOJ, EPC, Get/Set/Observable access rules, data types), so the oracle can be built from it directly.
2. **Skip most of Stage 1–3.** The OCR/vision pipeline isn't needed for the property tables. Use LLMs only for the prose parts (message-layer rules, conditions such as "valid only when...").
3. **Reuse the three-format schema.** JSON Schema for the frame (EHD, TID, SEOJ, DEOJ, ESV, OPC, then EPC/PDC/EDT); Markdown for per-property conditions. Replace the Mermaid state machine with **device-property state** (e.g. operation status, mode), since there is little session state at protocol level.
4. **"Function code = state" does not transfer directly.** The closest equivalent is (ESV, EPC) plus the response type, including SNA (service-not-available) replies and the property value after a Set.
5. **Replace the LLM consistency loop with deterministic checks where possible.** Validate generated schemas and seeds against the structured spec (does this EPC exist for this EOJ, is it settable, does the length match the type). Use the LLM only where rules are in prose.
6. **Keep the two-stage seed pipeline,** but replace `afl-tmin` with an "accepted by the device" filter if the target is a closed-source device (no instrumentation). The A2/A3 results are a warning: unconstrained LLM seeds can lower results, so always validate.
7. **Adopt record-then-check with clause citation.** Record (request, response) pairs, sample the rest, run checks in batch after the campaign, and require every finding to cite the spec clause. Put deterministic rules first (Set then Get returns the new value; non-writable property is rejected; value outside range is rejected) and use the LLM for the rest.
8. **Use the bug taxonomy** (strict non-conformance, fragile error handling, implementation logic flaws) and the replay → locate clause → report validation steps.
9. **Evaluation design to copy:** give every baseline the same adapter; report states, transitions, branches and bugs separately; keep LLM calls out of the loop.
10. **Candidate logic bugs to test (hypotheses, not findings).** The paper's bugs suggest analogues: a device that handles only the first property when OPC > 1, mismatch between PDC and the real data length, wrong handling of partial failure in multi-property requests, and non-zero status or reserved fields being accepted.

Differences to keep in mind: ECHONET Lite runs over UDP (unicast and multicast) with asynchronous notifications, so message boundaries are easy (one datagram), but request/response matching (TID) and unsolicited INF messages need care in the adapter.

## Conclusion

AFL-ICP argues that the spec should drive fuzzing on both sides: it generates the grammar and seeds on the input side and acts as the conformance oracle on the output side. The engineering is solid (LLM offline only, same adapter for all baselines, clause-grounded findings), but the semantic oracle is the least measured part, and the heaviest components (PDF understanding) are the least relevant when the spec is already structured. For ECHONET Lite, the most reusable parts are the schema design, the seed pipeline with validation, and the record-then-check oracle.

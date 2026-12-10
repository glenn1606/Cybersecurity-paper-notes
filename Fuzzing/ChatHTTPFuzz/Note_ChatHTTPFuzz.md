# Paper Summary: ChatHTTPFuzz

**Paper:** *ChatHTTPFuzz: Large Language Model-Assisted IoT HTTP Fuzzing*
**Authors:** Zhe Yang, Hao Peng, Yanling Jiang, Xingwei Li, Haohua Du, Shuhai Wang, Jianwei Liu (Beihang University and others)
**Venue:** arXiv 2411.11929v1, Nov 2024 (preprint)

## What problem does it solve?

IoT devices (routers, NAS, cameras) expose HTTP management interfaces, and these are a common attack surface. Fuzzing them is inefficient for three reasons:

- **Byte-level mutation** (Mutiny, FirmAFL) breaks the HTTP structure, so most packets are rejected before reaching real logic.
- **Template tools** (Boofuzz, Peach) keep packets valid, but a human has to mark which fields can be mutated, for every device.
- **Seeds are limited.** They come from captured browser traffic, so the fuzzer only tests the requests, routes and parameter values that someone already used in the web UI.

## Why is it a problem? (the key insight)

The most valuable bugs sit behind values and routes that never appear in traffic (e.g. a handler that only runs when `action=del`, or a command injection reachable only when a certain parameter equals a specific string). Random mutation cannot guess those values; the backend code *knows* them.

## How does it work?

1. **LLM labels variable fields** in each captured request (header and body parsed separately, few-shot prompts, temperature 0) and stores them as a **seed template**: the packet with variable positions marked, a field set with types, and a mutation space (candidate values) per field.
2. **Seed template enrichment from code.** The backend handler code is extracted by static analysis (IDA, using the router's routing table or CGI files). The LLM reads it to (a) generate **new requests for routes that never appeared in traffic**, and (b) **extend each field's value set** from comparisons in the code (`strcmp` against valid strings, `sscanf` formats like `%d:%d:%s`).
3. **Mutation** uses the template: type-aware values (boundary numbers, decode-mutate-re-encode for Base64/URL encoding), special characters, an exploit dictionary, and LLM-suggested values from the mutation space.
4. **Scheduling.** Thompson sampling over templates, extended with two heuristic factors (favor rarely tested templates; favor templates with a large mutation space).
5. **Oracle (blackbox):** command injection is detected by embedding a template ID in the injected command; buffer overflow by a connection reset. A module keeps the login session alive.

Evaluated on real consumer devices (Cisco, D-Link, Tenda, TP-Link and others) against Boofuzz, Snipuzz and Mutiny; it reports more vulnerabilities, including new CVEs.

## What to take away

- **Use the LLM for two narrow jobs:** labeling fields (turning a packet into a template) and reading code or spec to find *meaningful values*. Mutation and scheduling stay deterministic and fast.
- **The seed template is the central data structure.** Everything else (mutation, scheduling, enrichment) reads from or writes to it.
- **The main gain comes from seed enrichment**, not from the scheduler. The paper's own ablation shows enrichment matters a lot and scheduling mostly speeds things up.
- **Valid structure plus meaningful values** beats random bytes: the packet passes the parser and reaches the handler.

## Possible improvements

1. **It is not really blackbox.** Enrichment needs the firmware's backend code, so each device needs manual setup (obtaining firmware, reverse engineering with IDA, session packets). For devices without accessible firmware, a different knowledge source is needed.
2. **Evaluation and oracle are thin.** The reported vulnerability counts are not consistent between the abstract, introduction and results sections, and the LLM's accuracy is only checked on small hand-picked samples (a few dozen code snippets and packets). The oracle also covers only command injection and crashes (connection reset), so logic bugs without a crash are not detected.

## What can be applied to ECHONET Lite

- **Seed template for an ECHONET Lite frame:** fixed parts (EHD1/EHD2), variable parts (TID, SEOJ, DEOJ, ESV, OPC, then EPC/PDC/EDT). Mark which fields are mutable and what type each has. PDC must be recomputed when EDT changes, like Content-Length in HTTP.
- **Replace "backend code" with the device spec.** ChatHTTPFuzz reads code to find valid values; for ECHONET Lite the EDO already lists each property's value range, size and access rule. This makes the mutation space (and the "routes never seen in traffic", i.e. EOJ/EPC pairs the device supports but traffic never used) available without reverse engineering, and it works on closed-source devices.
- **Use the LLM only where the spec is prose.** Labeling frames and enumerating valid (EOJ, EPC, ESV) combinations can be done deterministically from the EDO. The LLM adds value for conditional rules and realistic values that the tables do not state.
- **Type-aware mutation:** boundary values and wrong sizes per EPC, plus length-field mismatches (PDC vs actual EDT length, OPC vs actual property count).
- **Scheduling for blackbox:** treat each (EOJ, EPC, ESV) template as an arm, and use a *new response type* (for example a different SNA reply) as the reward, since there is no coverage on a closed device.
- **Oracle adaptation:** ECHONET Lite is UDP, so there is no connection reset. Use a liveness probe instead (send a benign Get on a standard property after each batch and see whether the device still answers), and add a spec-based check such as Set then Get.
- **No login or session handling** is needed, which makes the harness simpler than for HTTP.

#  Cybersecurity Research Paper Notes

> A daily collection of personal reading notes, technical analyses, and security research breakdowns.

---

## 📌Overview

This repository serves as a continuous learning journal focused on cyber security. Each note extracts technical exploitation/mitigation mechanics, and actionable takeaways.

---

## 📂 Repository Structure

```text
.
├── AI-Security/          
├── Binary-Exploitation/  
├── Cloud-Security/       
├── IoT-Security/         
├── Web-Defensive/         
└── README.md
```
## Reading Log

| Date Read | Paper Title | Venue / Year | Domain | Key Takeaway (1-Sentence) | Note Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
|2026-02-10 | Bitcoin: A Peer-to-Peer Electronic Cash System | Satoshi Nakamoto 2008 | Cryptography | A introduction about bitcoin | [Implemented repo](https://github.com/glenn1606/Bitcoin/blob/main/blockchain.py) |
| 2026-08-18 | A Survey on IoT Security: Requirements, Challenges, and Solutions | Elsevier 2019 | IoT Security | Structural breakdown of 3-layer IoT architecture attacks and mitigation strategies. | [Read Note](./IOT-Security-Notes/2019-HaddadPajouh-iot-security-survey/2019-HaddadPajouh-iot-security-survey.md) |
| 2026-08-31 | A survey of Machine learning and Deep Learning for IOT | IEEE 2020 | IoT Security | Overview of recent ML and DL technology in IoT security | [Read Note](./IOT-Security-Notes/ML-DL%20survey/ML-DL-in-IOT.md) |
| 2026-09-7  | FlowFence: Practical Data Protection for Emerging IoT Application Frameworks | USENIX Security '16 | IoT Security | An IFC (Information Flow Control) between data sources and sinks | [Read Note](./IOT-Security-Notes/Practical-Data-Protection-IOT/Notes.md) |
| 2026-09-13 | FIPS PUB 202 (SHA-3 Standard) | NIST | Cryptography | Introduces the SHA-3 family, designed to supplement the older SHA-2 family | [Read Note](./Cryptography/Hashing/FIP%20202%20SHA3/Notes.md) |
| 2026-09-19 | The Art, Science, and Engineering of Fuzzing: A Survey |  IEEE '19 | Fuzzing |  give the field a common vocabulary, one general model that fits every kind of fuzzer, and a taxonomy of the literature | [Read Note](./Fuzzing/Fuzzing%20Art,%20Science,%20and%20Engineering/readme.md) |
|2026-09-26|Machine Learning for input fuzzing | Arxiv '17 |Fuzzing | Using RNN to generate fuzzing input | [ReadNote](./Fuzzing/Machine%20Learning%20for%20Input%20Fuzzing/readme.md) |
|2026-10-11| mGPTFuzz | USENIX '24 | Fuzzing | Large Language Model Assisted Fuzzing of Matter IoT Devices | [ReadNote](./Fuzzing/mGPTFuzz/Note.md) |
|2026-10-18| ChatAFL | NDSS '24 | Fuzzing | Large Language Model Assisted Fuzzing of Internet Protocols | [ReadNote](./FuzzingIOT-Security-Notes/Karonte_Detecting_Insecure_Multi-binary_Interactions_in_Embedded_Firmware/Note_Karonte.md/ChatAFL/note.md) |
|2026-10-26| FirmAFL | USENIX '24 | Fuzzing | Augmented Process Emulation for Fuzzing | [ReadNote](./Fuzzing/FirmAFL/Note_FirmAFL.md)|
|2026-11-2 | eModelGen | IEEE '23 | ECHONET Lite | Automated Data Model Generation For ECHONETLITE From Textual Specifications | [ReadNote](./Fuzzing/Automated%20Data%20Model%20Gen%20From%20Textual%20Spec/Note_eModelGen.md) |
|2026-11-10| Karonte | IEEE & S&P '20| IOT | Detecting Insecure Multi-binary Interactions in Embedded Firmware | [ReadNote](./Detecting%20Insecure%20Multi-binary%20Interactions%20in%20Embedded%20Firmware) |
|2026-11-17 | WYCINWYC | NDSS '18 | Fuzzing | Why fuzzing embedded devices under-detects bugs | [ReadNote](./Fuzzing/WhatYouCorruptIsNotWhatYouCrash/Note_WYCINWYC.md) |
|2026-11-24| AFL-ICP | arXiv '26 | Fuzzing | Specification-guided fuzzing: LLM turns ICP specs into grammar, seeds and a conformance oracle | [ReadNote](./Fuzzing/AFL-ICP/Note_AFL-ICP.md) |
|2026-12-05| ChatHTTPFuzz | arXiv '24 | Fuzzing | LLM labels HTTP fields into seed templates and reads backend code to enrich seeds for IoT web fuzzing | [ReadNote](./Fuzzing/ChatHTTPFuzz/Note_ChatHTTPFuzz.md) |

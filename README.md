## Ioja Iustin-Dan - offensive security research

Vulnerability researcher and exploit developer. I find real bugs in real software,
build the tooling that finds more of them, and learn the internals by implementing
them from scratch. Telecommunications student in Cluj-Napoca; security since 6th grade,
professionally since 2026.

**Focus:** web/CMS source auditing · C/C++ memory safety · binary exploitation · fuzzer and static-analysis tooling

---

### Disclosed CVEs
Real vulnerabilities I found, reported, and saw fixed before publishing.

- **CVE-2026-92812** - Decap CMS path traversal (read/write/delete), **Critical, CVSS 9.8**. Found and reported.
- **CVE-2026-155176** - Omeka S SSRF via media ingest, CVSS 5.3. Found and reported.

Each with root-cause analysis, PoC, and a reproducible Docker lab: **[CVEs](https://github.com/iojaiustin/CVEs)**

### Tooling
- **[darwin](https://github.com/iojaiustin/darwin)** - coverage-guided fuzzer in C++, written end to end:
  CMPLOG/input-to-state, a hand-rolled forkserver, SanCov + QEMU coverage backends, crash dedup/triage.
  Built to understand the modern greybox stack by implementing each piece, not wiring tools together.
- **[ambush](https://github.com/iojaiustin/ambush)** - context-aware taint analysis for PHP, a fork of laruence/taint.
  Judges not just whether user input reaches a sink but whether the sanitizer fits the context it lands in,
  catching escaped-but-inadequate bugs (htmlspecialchars with ENT_COMPAT inside a single-quoted attribute)
  that binary taint tools miss. Seven injection families across procedural and OOP sinks; the verdict is
  computed from the bytes the runtime actually produced, not statically approximated.

### Binary exploitation
Working through a linear roadmap: stack/ROP -> heap -> modern mitigations -> Windows kernel -
one write-up per technique, re-solved from scratch to check retention.
-> **[Writeups](https://github.com/iojaiustin/Writeups)**

---

Learning toward OffSec OSED. Building a public portfolio of PoCs and CVEs rather than collecting certs.

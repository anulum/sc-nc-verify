<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SC-NC-VERIFY — repository foundation
-->

<p align="center">
  <img src="docs/assets/sc-nc-verify_header.png" width="1280" alt="SC NeuroCore Verify: Equivalence proofs between a network and its compiled form, formal checks, fault-injection and resilience campaigns, and the evidence packets that carry results to safety cases and acceptance">
</p>

# SC-NC Verify

[![Repository correctness](https://github.com/anulum/sc-nc-verify/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/sc-nc-verify/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/sc-nc-verify)](https://api.reuse.software/info/github.com/anulum/sc-nc-verify)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17638/badge)](https://www.bestpractices.dev/projects/17638)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24988047.svg)](https://doi.org/10.5281/zenodo.24988047)

SC-NC Verify is being built as the verification layer split out of SC-NeuroCore: the equivalence proofs between a network and its compiled form, the fault-injection campaigns that test its resilience, and the formal verification standard and evidence packets that carry the results to safety cases and acceptance. It imports SC-NC Core, SC-NC Catalogue, SC-NC Engine, SC-NC Analysis and SC-NC Compiler. This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed equivalence prover, fault-campaign runner, evidence-packet issuer or qualified record schema.

SC-NC Verify is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

**What does not exist yet:**
- any code moved from SC-NeuroCore;
- a registered runtime record schema;
- an installed equivalence prover, fault-campaign runner or evidence-packet issuer.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| IR equivalence proof | A proof that two network representations are equivalent, with its method, scope and solver |
| Fault campaign | A set of injected faults, their sites and models, and the outcomes |

**Schemas it takes over from SC-NeuroCore:** sc-neurocore.formal-snn-verification-standard (v1) and sc-neurocore.evidence-packet (v1).

**Static imports:** only SC-NC Core, SC-NC Catalogue, SC-NC Engine, SC-NC Analysis and SC-NC Compiler.

**Records read without importing their code:** Neuro Safety Case, Experiment Ledger and Circuit Acceptance read this repository's records.

**Records it reads without importing their code:** those of SC-NC Catalogue, SC-NC Analysis, SC-NC Compiler, Mutation SNN and SC Stream Prover.

**Code planned to move here from SC-NeuroCore,** package by package, when SC-NeuroCore's split import gate allows it: `formal`, `verification`, `fault_injection`, `resilience` and `safety_cert`.

**Explicit non-claims and operating boundaries:**
- It issues no certification and no sign-off; it produces evidence for others to judge.
- A bounded proof covers its bound only.

## Current tooling

Repository controls inspect:
- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future record will carry its source and environment digests, its numeric formats where it has them, and its explicit verification boundary. None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**
- a hosted service or released package;
- a performed simulation, hardware measurement or benchmark result.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation
The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-11-22. Requests for permission: contact the
rightsholder through the contact listed in this repository.

---
type: priority-pid
title: ORCID
description: A persistent identifier for researchers that records their track record and verified affiliations, adopted nationally in Australia through the Australian ORCID Consortium and held in MCDS person, student, graduate and staff objects.
resource: https://orcid.org
tags: [priority-pid, orcid, researcher-identifier, mcds]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-07-23
aliases: [ORCID, ORCID iD, Open Researcher and Contributor ID]
---
# ORCID

**Summary**: ORCID is a persistent identifier for researchers; its national adoption in Australia through the Australian ORCID Consortium is cited in the Strategy as demonstrated proof of PID value, saving researchers an estimated 3-4 days per grant application (source: australian-national-pid-strategy-2024.pdf).

**Sources**: [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md), [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

Adoption of ORCID in Australia has already demonstrated the value of [PIDs](persistent-identifier.md). The *Incentives to invest in identifiers* report (Brown, Jones, Meadows & Murphy, 2022) estimates that by using ORCID iDs to populate research grant applications, the Australian Research Council (ARC) has saved researchers up to 3 or 4 days per grant application (source: australian-national-pid-strategy-2024.pdf).

The Strategy attributes this benefit to a national approach: a broad, open and inclusive consultation process that included the collaborative development and launch of the model for the **Australian ORCID Consortium** (source: australian-national-pid-strategy-2024.pdf). Dr Joe Shapter, Chair of the Australian ORCID Governance Committee, was a member of the [ARDC](ardc.md)-convened National PID Strategy Taskforce that developed the Strategy (source: australian-national-pid-strategy-2024.pdf).

## What it is

ORCID is the leading global PID that captures the long-term track record of researchers (and research students), including their affiliations, activities and significant outputs. ORCID records act as transferable academic profiles, to which institutions, publishers and funders can contribute verified information. Having an ORCID is an emerging requirement of research funding bodies (source: Guide for MCDS and the Australian PID Strategy.md). ORCID is an independent, centralised global registry (see [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md)).

## In MCDS

- Stored as an `entityUniqueID` with `systemID` "ORCID" in `personUniqueIDs`, `studentUniqueIDs`, `graduateUniqueIDs` or `staffUniqueIDs` (source: Guide for MCDS and the Australian PID Strategy.md). See [MCDS PID Schema Objects](mcds-pid-schema-objects.md) and [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md).
- Investigators, award recipients, project contributors and output contributors all link to party records that must capture an ORCID.

## Implementation advice and funder position

Collect only authenticated or verified ORCIDs, never manually entered ones, use ORCID metadata to populate local records, and write verified information back to ORCID profiles (source: Guide for MCDS and the Australian PID Strategy.md). See [PID Information System Implementation](pid-information-system-implementation.md). The ARC and NHMRC require or plan to require ORCIDs for grant personnel. See [Funder PID Requirements](funder-pid-requirements.md).

## Advice for vendors: AAF login

The ARDC Product Manager for Persistent Identifier Services advises vendor developers to examine how authorisation and identity work in Australia and to consider integrating with AAF (Australian Access Federation) login, collecting the appropriate tokens and ORCID iDs through it. The AAF and ORCID websites hold technical guidance, and AAF runs the [Australian ORCID Consortium](https://aaf.edu.au/services/australian-orcid-consortium/) (source: 2026-12-22 PID Product Manager interview.txt). See [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md) and [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md).

## Related pages

- [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md)
- [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md)
- [Persistent Identifier (PID)](persistent-identifier.md)
- [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md)
- [ARDC](ardc.md)
- [RAiD](raid.md)
- [ROR](ror.md)
- [DOI](doi.md)
- [MCDS PID Schema Objects](mcds-pid-schema-objects.md)
- [Funder PID Requirements](funder-pid-requirements.md)

## Citations

- [1] [Australian National Persistent Identifier (PID) Strategy 2024](https://doi.org/10.5281/zenodo.10656276)
- [2] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [3] [ORCID record documentation](https://info.orcid.org/documentation/integration-guide/orcid-record/) (cited by the guide)
- [4] [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)
- [5] [Australian ORCID Consortium (AAF)](https://aaf.edu.au/services/australian-orcid-consortium/) (link supplied by Lyle Winton)

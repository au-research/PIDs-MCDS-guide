---
type: priority-pid
title: RAiD (Research Activity Identifier)
description: A persistent identifier for research activities and projects, acting as a correctable, evolving metadata record that links contributors, organisations, funding and outputs; held in MCDS researchProject objects.
resource: https://www.raid.org/
tags: [priority-pid, raid, research-activity-identifier, mcds]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-07-23
aliases: [RAiD, RAiDs, Research Activity Identifier]
---
# RAiD (Research Activity Identifier)

**Summary**: RAiD is an emerging global standard for representing a research activity or project, acting as a historical and evolving metadata profile of that activity (source: Guide for MCDS and the Australian PID Strategy.md). It is one of the five priority PIDs in the Australian National PID Strategy.

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md), [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md)

---

## What it is

A RAiD allows recognition of all contributors, participating organisations, and funding and infrastructure contributions, linking them to every output and to subsequent projects, including those occurring long after the project's official completion. Unlike publication and output DOIs, a RAiD is a correctable record of recognition and contributions that continues to link to the eventual impact of an activity (source: Guide for MCDS and the Australian PID Strategy.md).

RAiD is a separate identifier from a [DOI](doi.md), but it leverages the DataCite infrastructure (see [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md)). The example RAiD in the guide has the form `https://raid.org/10.71826/e2a29a82`.

## In MCDS

- Stored in the `projectUniqueIDs` array of a `researchProject`, as an `entityUniqueID` with `systemID` "RAiD" (source: Guide for MCDS and the Australian PID Strategy.md). See [MCDS PID Schema Objects](mcds-pid-schema-objects.md) and [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md).
- In RAiD metadata, `relatedObject` lists the DOIs of outputs and `contributor` lists contributor ORCIDs. In ORCID metadata, the `memberships` section can list a RAiD (see [MCDS Rich Linking](mcds-rich-linking.md)).
- Other objects (researchApplication, researchAward, researchResource, researchData, researchOutcome and researchImpact) link to a researchProject to reach its RAiD.

## Implementation advice

Systems should record a RAiD as the primary identifier for projects, read RAiD metadata, and mint and update RAiDs. An institution should not assume it is the sole authority for a project RAiD, so systems should read the record before updating it and check for an existing RAiD before minting one (source: Guide for MCDS and the Australian PID Strategy.md). See [PID Information System Implementation](pid-information-system-implementation.md).

## Funder position

The ARC will encourage Administering Organisations to mint a RAiD for ARC funded projects and will request them where available (source: Guide for MCDS and the Australian PID Strategy.md, quoting the ARC PID Action Plan). See [Funder PID Requirements](funder-pid-requirements.md).

## Maturity and adoption advice

The ARDC Product Manager for Persistent Identifier Services describes RAiD as the far end of the maturity model. Her advice is that organisations should not use RAiD until they use PIDs consistently and have systems lined up to pass them through. Once that is in place, a RAiD can collect the funder, grant, people, project details, data inputs and outputs, and research objects. She also called connectivity around funding a good lever for implementing RAiDs maturely (her opinion). See [PID System Integration and Maturity](pid-system-integration-and-maturity.md).

ARDC provides a [RAiD service](https://ardc.edu.au/services/ardc-identifier-services/raid-research-activity-identifier-service/). The RAiD Implementers Interest Group (RIIGr) supports people implementing RAiD, and the RDA does not yet have a RAiD working group (the interviewee expects one). See [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md).

(source: 2026-12-22 PID Product Manager interview.txt)

## Related pages

- [PID System Integration and Maturity](pid-system-integration-and-maturity.md)
- [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md)
- [Persistent Identifier (PID)](persistent-identifier.md)
- [ARDC](ardc.md)
- [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md)
- [ORCID](orcid.md)
- [ROR](ror.md)
- [DOI](doi.md)
- [IGSN](igsn.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [Australian National Persistent Identifier (PID) Strategy 2024](https://doi.org/10.5281/zenodo.10656276) (mentions RAiD only through the ARDC RAiD Product Manager's Taskforce role, Dr Shawn Ross)
- [3] [RAiD core metadata](https://metadata.raid.org/en/v1.6/core/core.html) (cited by the guide)
- [4] [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)
- [5] [ARDC RAiD Service](https://ardc.edu.au/services/ardc-identifier-services/raid-research-activity-identifier-service/)

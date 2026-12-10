---
type: priority-pid
title: ROR (Research Organization Registry)
description: The global standard for unambiguously identifying research organisations, held in MCDS organisation objects as an organisationUniqueID with type "ROR".
resource: https://ror.org
tags: [priority-pid, ror, research-organization-registry, mcds]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-07-23
aliases: [ROR, RORs, Research Organization Registry, Research Organisation Registry]
---
# ROR (Research Organization Registry)

**Summary**: ROR is the global standard for unambiguously identifying research organisations (source: Guide for MCDS and the Australian PID Strategy.md). It is one of the five priority PIDs in the Australian National PID Strategy. The 2024 Strategy document itself does not mention ROR.

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## What it is

Collaborating organisations provide significant funding, intellectual property, support and infrastructure to many research strategies and projects. RORs help organisations identify the external research outputs they have contributed to, and identify significant outcomes, impact and high-value collaborators. This business intelligence supports internal and external reporting, investment analysis, policy analysis and decision making (source: Guide for MCDS and the Australian PID Strategy.md).

RORs track organisations over time regardless of name changes, parent and subsidiary relationships, and changing internal structures. Any organisation that produces, funds, facilitates, manages, publishes or is involved in scholarly research can obtain one. ROR is an independent, centralised global registry, not part of the DOI system (see [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md)).

## In MCDS

- Stored in the `organisationUniqueIDs` array of an `organisation`, as an `organisationUniqueID` with `organisationUniqueIDType` "ROR" and `organisationID` carrying the `https://ror.org/` prefix (source: Guide for MCDS and the Australian PID Strategy.md). See [MCDS PID Schema Objects](mcds-pid-schema-objects.md).
- Other objects link to an organisation to carry a ROR: administering organisations (applications, projects), recipient organisations and funding parties (awards), publishers (outputs) and resource administrators.
- Using a ROR to show who maintains a property's definition or format in shown in some MCDS examples but is not a requirement of the National PID Strategy.

## Implementation advice and funder position

Systems should record a ROR as the primary identifier for any organisation, and institutions must be able to apply their own ROR to released metadata (source: Guide for MCDS and the Australian PID Strategy.md). The ARC requires ROR identifiers for Administering Organisations applying for grants, and NHMRC plans to require them. See [Funder PID Requirements](funder-pid-requirements.md).

## Related pages

- [Persistent Identifier (PID)](persistent-identifier.md)
- [ORCID](orcid.md)
- [RAiD](raid.md)
- [DOI](doi.md)
- [IGSN](igsn.md)
- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [ROR Scope and Criteria for Inclusion](https://ror.org/registry/#scope-and-criteria-for-inclusion) (cited by the guide)
- [3] [ROR data structure](https://ror.readme.io/docs/ror-data-structure) (cited by the guide)

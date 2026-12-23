---
type: concept
title: PID Information System Implementation
description: Advice from the MCDS guide for institutional information systems on sourcing, capturing, minting and maintaining PIDs, including the three source-of-truth scenarios.
tags: [pid, implementation, information-systems, orcid, raid, doi, ror, institutions]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [PID implementation advice, PIDs Implementation Guide for Institutions]
---
# PID Information System Implementation

**Summary**: Information systems may take source-of-truth data from PID metadata, or hold the data used to populate PID metadata. The guide lists three scenarios and a set of recommendations, mostly drawn from the PIDs Implementation Guide for Institutions (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

[MCDS](mcds-mortarcaps-higher-learning-data-standard.md) is not primarily concerned with information systems, but the National PID Strategy also cares about the quality, completeness and availability of information, so the guide includes implementation advice. It is mainly sourced from the *PIDs Implementation Guide for Institutions*, co-developed by the Institutions Stakeholder Action Group of the Australian National PID Strategy (source: Guide for MCDS and the Australian PID Strategy.md).

## Three source-of-truth scenarios

1. **Internal source, internally managed, used to maintain a PID or write to PID metadata.** Examples: institutionally maintained project RAiDs, institutionally updated ORCID profiles, repositories publishing outputs with minted DOIs, and facility registers publishing instruments with minted DOIs.
2. **External source, obtained from PID metadata, with the PID kept as a persistent reference.** Source information can be checked or updated periodically from PID metadata. Examples: externally awarded grant DOIs, externally led project RAiDs, and ORCID profiles used to collect new publications.
3. **Internal source, internally managed, with an associated externally managed PID kept as a persistent reference.** Examples: outputs with a publisher-created DOI, and records of external organisations with RORs. There is often little overlap between administrative data and PID metadata, or the metadata rarely changes, so systematic checking may not be needed.

(source: Guide for MCDS and the Australian PID Strategy.md)

Capturing an associated PID on core records can reduce manual data entry, increase accuracy and prevent duplicate records. PIDs also let researchers and external collaborators be tracked across applications, awards, projects, outputs and resource usage.

## Recommendations by PID

**[ORCID](orcid.md)**

- Capture ORCIDs for everyone involved in research, to prevent duplicates and to track activities across appointments, affiliations and external collaborations.
- Collect only authenticated or verified ORCIDs (verified by the owner through ORCID, or by other organisations such as funders and publishers). Do not enter them manually.
- Capture a verified ORCID first, then use its metadata to populate local metadata and record links.
- Depending on local policy, show ORCIDs on profile systems, expert directories, project pages and repositories, and embed them in machine-readable metadata.
- Depending on local policy, write verified information (employment, education, awards, projects, outputs) back to researchers' ORCID profiles, with the organisation as trusted source.
- A researcher's ORCID profile can be used to harvest new research outputs.

**[ROR](ror.md)**

- Record a ROR as the primary identifier for any organisation.
- Systems that create or update PIDs, or provide information across institutional boundaries, must let the administering institution apply its own ROR to the released metadata.
- Any organisation that produces, funds, facilitates, manages, publishes or is involved in scholarly research can obtain a ROR.

**[DOI](doi.md)**

- Record a DOI as the primary identifier for awards, outputs of all types, and research instruments or services.
- Capture a DOI first, then use its metadata to populate local data and links.
- For resources used by external collaborators, or where utilisation tracking through RAiDs is wanted, mint a DataCite DOI with `resourceTypeGeneral` set to `Instrument` or `Service`.

**[RAiD](raid.md)**

- Record a RAiD as the primary identifier for research projects, and be able to read RAiD metadata, and to mint and update RAiDs.
- An institution should not assume it is the sole authority for a project RAiD. Read the RAiD metadata record for updates before updating it, and check for an existing RAiD before minting a new one.
- For multi-institution projects, the lead or administering institution should be able to create a RAiD populated with its system metadata and links.
- RAiDs can disseminate current project information to collaborators and stakeholders, and let collaborators verify local records. Over time, RAiD metadata becomes a history and map of a project's outcomes that can be used to evaluate impact.

(All bullets: source: Guide for MCDS and the Australian PID Strategy.md.)

## Related pages

- [MCDS Rich Linking](mcds-rich-linking.md)
- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)
- [Funder PID Requirements](funder-pid-requirements.md)
- [Persistent Identifier (PID)](persistent-identifier.md)
- [PID System Integration and Maturity](pid-system-integration-and-maturity.md)
- [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [PIDs Implementation Guide for Institutions](https://doi.org/10.5281/zenodo.18383351) (recipes: Researcher Profiles and ORCID; Grants Management; Project and Activity Tracking, and RAiD; Infrastructure, Facilities, Platforms and Instruments). Cited by the guide, not separately verified.
- [3] [ROR Scope and Criteria for Inclusion](https://ror.org/registry/#scope-and-criteria-for-inclusion) (cited by the guide)
- [4] [Best Practices: PIDs for Instruments](https://doi.org/10.5281/zenodo.7759200) (cited by the guide)
- [5] [Australasian Best Practices: Identifiers for Research Organisations and Facilities](https://doi.org/10.5281/zenodo.19658762) (cited by the guide)

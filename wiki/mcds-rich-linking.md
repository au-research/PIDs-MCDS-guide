---
type: concept
title: MCDS Rich Linking
description: The principle that each MCDS record stores only the PID that directly represents it and reaches associated PIDs through links to other MCDS records, with a worked project example.
tags: [mcds, pid, linking, raid, doi, orcid, metadata]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [Rich Linking, PID linking]
---
# MCDS Rich Linking

**Summary**: MCDS expects that, from any research entity, links to other entities are easy to identify. A record stores the PID that directly represents it, and holds associated PIDs only through internal-ID links to the associated records (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## The principle

The National PID Strategy wants each PID to link accurately to other associated PIDs, to build a fuller record of Australian institutions, researchers and research over time. For example, an ORCID profile has more value if it accurately reflects affiliation history, grants, project activities, journal articles and non-traditional outputs (source: Guide for MCDS and the Australian PID Strategy.md).

In practice, a staff record contains an ORCID, but the PIDs of that person's projects are not stored in the staff record. They sit in the linked MCDS project entities. Each MCDS record links to associated entities through properties or arrays holding internal IDs (source: Guide for MCDS and the Australian PID Strategy.md).

## Worked example: a project with many outputs and people

In MCDS (source: Guide for MCDS and the Australian PID Strategy.md):

- One `researchProject` holds a RAiD as an `entityUniqueID` in `projectUniqueIDs`.
  - `relatedOutputIDs` holds the internal ID of each `researchOutput`.
  - `projectLeadPartyID` and `participantPartyIDs` hold the internal IDs of each staff, student or person.
- Each `researchOutput` holds a DOI as a `researchIdentifier` in `researchUniqueIDs`.
- Each staff, student or person holds an ORCID as an `entityUniqueID` in the appropriate array.

In the PIDs themselves, in parallel:

- One [RAiD](raid.md) represents the project.
- Many [DOIs](doi.md) represent published works and non-traditional outputs (data, reports, presentations).
- RAiD metadata `relatedObject` holds each output DOI, and `contributor` holds each person's [ORCID](orcid.md).
- ORCID metadata `memberships` is where a RAiD associated with a researcher's profile can be listed.

The guide expects further indirect PID and MCDS links in such a scenario, which it leaves out for brevity.

## Recommended primary link directions

- Awards: projects and resources link to awards as the primary links, with outputs linking to awards via the project.
- Projects: link to awards as the primary links, with outputs and resources linking back to the project.
- Outputs: link to outputs via projects as the primary link, with awards and resources linking to outputs via the project.

(source: Guide for MCDS and the Australian PID Strategy.md, implementation advice for researchAward, researchProject and researchOutput)

## Related pages

- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)
- [MCDS PID Schema Objects](mcds-pid-schema-objects.md)
- [PID Information System Implementation](pid-information-system-implementation.md)
- [Persistent Identifier (PID)](persistent-identifier.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [RAiD metadata: relatedObjects](https://metadata.raid.org/en/latest/core/relatedObjects.html) (cited by the guide)
- [3] [RAiD metadata: contributors](https://metadata.raid.org/en/latest/core/contributors.html) (cited by the guide)

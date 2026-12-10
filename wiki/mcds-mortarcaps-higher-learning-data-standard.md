---
type: standard
title: MortarCAPS Higher Learning Data Standard (MCDS)
description: A data standard for higher learning, defined as JSON Schema files and explored through the InfoCAPS site, whose research administration objects this wiki maps to the Australian priority PIDs.
resource: https://www.mortarcaps.org/the-standard/
tags: [mcds, mortarcaps, data-standard, json-schema, infocaps, research-administration]
timestamp: 2026-12-10T18:00:00+11:00
created: 2026-12-10T18:00:00+11:00
aliases: [MCDS, MortarCAPS Higher Learning Data Standard, MortarCAPS Data Standard]
---
# MortarCAPS Higher Learning Data Standard (MCDS)

**Summary**: MCDS is a data standard published by MortarCAPS, defined by JSON Schema files, that includes research administration objects such as projects, awards and outputs. The guide this wiki ingests covers version 2.1.1 (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

## What the guide says about MCDS

The guide describes MCDS as a standard whose schema objects and properties can align with the [Australian National PID Strategy](australian-national-pid-strategy-2024.md). It focuses on how the five priority PIDs should be implemented within MCDS schema objects and properties (source: Guide for MCDS and the Australian PID Strategy.md).

MCDS and the National PID Strategy share the goal of making information systems more interoperable. Information systems and implementation are not the primary concern of MCDS, so advice on them in the guide comes mainly from the PIDs Implementation Guide for Institutions (source: Guide for MCDS and the Australian PID Strategy.md). See [PID Information System Implementation](pid-information-system-implementation.md).

## Schema files and tools

- The MCDS v2.1.1 package includes the JSON Schema files and sample files. MortarCAPS member organisations can download the package from the InfoCAPS site (https://infocaps.mortarcaps.org/) (source: Guide for MCDS and the Australian PID Strategy.md; membership detail provided by the user during ingest).
- The PID guide refers to the schema files `common-types.schema.json`, `parties.schema.json` and `researchadmin.schema.json`, and to the reference data file `reference/International/research-identifier-types-refdata-v1.0.0.json` (source: Guide for MCDS and the Australian PID Strategy.md).
- The InfoCAPS site also hosts a schema explorer (https://infocaps.mortarcaps.org/definitions) with a Relationship Graph and a Schema File Viewer. Users must log in to InfoCAPS first for the explorer links to work (source: Guide for MCDS and the Australian PID Strategy.md).
- One sample file in the package, `MCDSv2.1.1/samples/research-sample.json`, demonstrates four of the five priority PIDs across persons, organisations, projects, awards and outputs. This wiki does not hold a copy in `raw/`, because MortarCAPS members download the package from InfoCAPS (source: Guide for MCDS and the Australian PID Strategy.md; reason provided by the user during ingest).

## Conventions used in the guide

- Properties and nested objects are addressed with JSONPath query syntax (RFC 9535). The `@` notation refers to the current node, meaning the MCDS schema object being discussed, for example `@.entityID` (source: Guide for MCDS and the Australian PID Strategy.md).
- A `@.partyID` (or the equivalent for a party subtype such as `@.personID`) only has to be unique within the context of the message, so it is usually a local identifier. It is not a PID (source: Guide for MCDS and the Australian PID Strategy.md). See [MCDS Rich Linking](mcds-rich-linking.md).

## Related pages

- [MCDS PID Schema Objects](mcds-pid-schema-objects.md)
- [MCDS Object-to-PID Mapping](mcds-pid-object-mapping.md)
- [MCDS Rich Linking](mcds-rich-linking.md)
- [Persistent Identifier (PID)](persistent-identifier.md)
- [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md)

## Citations

- [1] [MortarCAPS: the MCDS standard](https://www.mortarcaps.org/the-standard/)
- [2] [InfoCAPS schema explorer](https://infocaps.mortarcaps.org/definitions) (login required)
- [3] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [4] [JSONPath (RFC 9535)](https://www.rfc-editor.org/info/rfc9535/)

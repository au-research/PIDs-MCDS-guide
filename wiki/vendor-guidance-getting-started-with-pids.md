---
type: guidance
title: "Vendor Guidance: Getting Started with PIDs"
description: Advice from the ARDC Product Manager for Persistent Identifier Services on how a vendor developer should begin supporting the five Australian priority PIDs in a product.
tags: [vendors, implementation, priority-pids, guidance, interview]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-12-23T12:00:00+11:00
aliases: [vendor advice, getting started with PIDs, vendor developer guidance]
---
# Vendor Guidance: Getting Started with PIDs

**Summary**: A vendor developer should start from the national strategy's five priority PIDs, learn how each is used in Australia and internationally, then fit the product to how disciplines and institutions work and to the systems it must connect with. This is advice given in an interview, not formal policy.

**Sources**: [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)

---

Siobhann McCafferty (ARDC Product Manager for Persistent Identifier Services) gave the following advice in order (source: 2026-12-22 PID Product Manager interview.txt).

## 1. Read the strategy

Read the [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md) to see the five priority PIDs: [ORCID](orcid.md), [ROR](ror.md), [DOI](doi.md), [RAiD](raid.md) and [IGSN](igsn.md). The strategy gives an order of things to work on.

## 2. Study each PID in use

Look at how each PID is used internationally and in Australia, then ask how the product can help that happen. Instruments are the worked example:

- Why and how are instruments identified?
- Which schemas must the platform use?
- How does the product link with other products used for the purpose?
- Does it allow bulk upload, on-the-fly machine-to-machine use, or manual entry only?

The interview's reference list includes best practice guides for instruments and facilities (see the [summary page](pid-product-manager-interview-2026-12-22.md), citations 7 and 8).

## 3. Fit the product to disciplines

Certain platforms are used more heavily by certain disciplines, and schema weighting changes by discipline. Geophysics already uses the schemas well and treats some non-mandatory fields as effectively mandatory. Astronomy will also be a big user. The humanities and medical research need sensitive data handling built in.

The interviewer summarised this as discipline-specific profiles, and the interviewee agreed. She also said institutions would benefit from a baseline profile alongside the discipline-specific ones. The transcript wording here ("like a plain packaging") is unclear, so treat this point as needing confirmation.

## 4. Support ROR and ORCID properly

- **ROR**: where the product records institutions or facilities, consider whether users need a facility to request a ROR through the platform, or only a lookup. See [ROR](ror.md).
- **ORCID**: examine how authorisation and identity work in Australia and consider integrating with AAF (Australian Access Federation) login, collecting the appropriate tokens and ORCID iDs through it. The AAF and ORCID websites hold technical guidance. See [ORCID](orcid.md).

## 5. Understand institutions

Examine how institutions manage their PIDs and connect them to other services, so the product can do the same. See [PID System Integration and Maturity](pid-system-integration-and-maturity.md) and [PID Information System Implementation](pid-information-system-implementation.md).

## 6. Link easily to other products

Some vendors already know this, but products should link readily to lab notebooks, in some cases directly to instruments (for example to collect calibration information), and to data storage, with PIDs flowing through each link.

## 7. Watch other PIDs

Build in capacity for identifiers beyond the five priorities. See [PIDs Beyond the Five Priorities](pids-beyond-the-five-priorities.md).

## Where to get help

See [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md).

## Related pages

- [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)
- [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md)
- [PIDs Beyond the Five Priorities](pids-beyond-the-five-priorities.md)
- [PID System Integration and Maturity](pid-system-integration-and-maturity.md)
- [PID Information System Implementation](pid-information-system-implementation.md)
- [Persistent Identifier (PID)](persistent-identifier.md)

## Citations

- [1] [2026-12-22 PID Product Manager interview.txt](../raw/2026-12-22%20PID%20Product%20Manager%20interview.txt)
- [2] [Best Practices: PIDs for Instruments (Version 2.0)](https://doi.org/10.5281/zenodo.19843233)
- [3] [Australasian Best Practices: Identifiers for Research Organisations and Facilities](https://doi.org/10.5281/zenodo.19658763)
- [4] [ARDC DataCite DOI Service](https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/) (offers a manual web interface and a machine-to-machine API)

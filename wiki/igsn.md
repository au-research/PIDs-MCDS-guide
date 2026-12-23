---
type: priority-pid
title: IGSN (International Generic Sample Number)
description: An international standard for identifying physical research samples; one of the five Australian priority PIDs but not yet referenced in the MCDS standard.
resource: https://ev.igsn.org/
tags: [priority-pid, igsn, international-generic-sample-number, mcds]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-07-23
aliases: [IGSN, IGSNs, International Generic Sample Number]
---
# IGSN (International Generic Sample Number)

**Summary**: IGSN is an international standard for identifying research physical samples. It is one of the five priority PIDs in the Australian National PID Strategy, but the MCDS standard does not refer to it at this point (source: Guide for MCDS and the Australian PID Strategy.md).

**Sources**: [Guide for MCDS and the Australian PID Strategy](guide-for-mcds-and-the-australian-pid-strategy.md)

---

- The guide gives no MCDS encoding rules for IGSN, and no MCDS object maps to it (source: Guide for MCDS and the Australian PID Strategy.md).
- IGSN is a separate identifier from a [DOI](doi.md), but it leverages the DataCite infrastructure. The guide's appendix links IGSN metadata recommendations that map onto DataCite DOIs, and gives an example IGSN `https://doi.org/10.60510/icdp5054ehw1001`, also written `igsn:10.60510/icdp5054ehw1001` (source: same). See [DOI Registration Agencies and Authorities](doi-registration-agencies-and-authorities.md).

## ARDC service

ARDC runs an [IGSN Service](https://ardc.edu.au/services/ardc-identifier-services/international-generic-sample-number-service/) that mints IGSNs for physical samples at no cost to Australian researchers and institutions. Users must first register for the ARDC DataCite DOI Service (source: the service page, checked 23 December 2026; listed in [PID Product Manager interview](pid-product-manager-interview-2026-12-22.md)).

## Related pages

- [Persistent Identifier (PID)](persistent-identifier.md)
- [ORCID](orcid.md)
- [RAiD](raid.md)
- [ROR](ror.md)
- [DOI](doi.md)

## Citations

- [1] [Guide for MCDS and the Australian PID Strategy](../raw/Guide%20for%20MCDS%20and%20the%20Australian%20PID%20Strategy.md)
- [2] [IGSN metadata recommendations (DataCite)](https://support.datacite.org/docs/igsn-id-metadata-recommendations) (cited by the guide)
- [3] [ARDC IGSN Service](https://ardc.edu.au/services/ardc-identifier-services/international-generic-sample-number-service/)

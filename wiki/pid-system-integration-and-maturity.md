---
type: concept
title: PID System Integration and Maturity
description: Advice that PIDs should flow between institutional and facility systems, that grants and funding are the hardest connection, and that the most mature stage links everything through a project-level identifier.
tags: [integration, maturity, institutions, funding, raid, interview]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-12-23T12:00:00+11:00
aliases: [PID flow, PID maturity, system connectivity, PID integration]
---
# PID System Integration and Maturity

**Summary**: PIDs only deliver value when they flow between connected systems. The interviewee advises that organisations first use PIDs consistently and connect their systems, and only then adopt RAiD, which sits at the far end of the maturity model.

**Sources**: [PID Product Manager interview (22 December 2026)](pid-product-manager-interview-2026-12-22.md)

---

This page records advice from Siobhann McCafferty (ARDC Product Manager for Persistent Identifier Services) (source: 2026-12-22 PID Product Manager interview.txt). Statements of opinion are labelled as her advice.

## Where PIDs should flow

Institutional integration covers both system-to-system connection and collecting the right information. The interviewee gave these examples of systems that need connecting (they are examples, not a fixed chain):

- Research management, ethics, and the library. The library often holds publications and sometimes storage for datasets, and research management and research outputs connect to it.
- High performance computing (HPC), where time, inputs and outputs are recorded.

PIDs should flow through all of these, but often the systems are not connected. Products should also link to lab notebooks, instruments and data storage (see [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md)). For how an information system should source and maintain PIDs, see [PID Information System Implementation](pid-information-system-implementation.md).

## Grants and funding are hardest

The interviewee said grants and funding have been complicated and difficult. The example is connecting an ARC grant to the institutional research or project management system, and then to the services used at an NCRIS facility and at other organisations. For funder positions on PIDs, see [Funder PID Requirements](funder-pid-requirements.md).

## RAiD at the far end of the maturity model

The interviewee's advice:

- If RAiDs are used, they take away many of these problems, because a RAiD can collect the funder, grant, people, project details, data inputs and outputs, and the research objects.
- Without interconnected systems, RAiD cannot be used. She tells organisations not to use RAiD until the rest is in line: the organisation must use PIDs and have systems lined up to pass them through.
- Asked whether funding connectivity is a good way to work out how to implement RAiDs maturely, she agreed and called it a good lever (her opinion).

See [RAiD](raid.md).

## Maturity tools

The reference list in the interview includes a *PIDs Capability & Maturity Model for Institutions* and a *PIDs Implementation Guide for Institutions* (see the [interview summary](pid-product-manager-interview-2026-12-22.md), citations 5 and 6). The interview did not discuss their contents, so this wiki does not summarise them yet.

## Related pages

- [RAiD](raid.md)
- [PID Information System Implementation](pid-information-system-implementation.md)
- [MCDS Rich Linking](mcds-rich-linking.md)
- [Funder PID Requirements](funder-pid-requirements.md)
- [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md)

## Citations

- [1] [2026-12-22 PID Product Manager interview.txt](../raw/2026-12-22%20PID%20Product%20Manager%20interview.txt)
- [2] [PIDs Capability & Maturity Model for Institutions](https://doi.org/10.5281/zenodo.18383425)
- [3] [PIDs Implementation Guide for Institutions](https://zenodo.org/records/18383351)

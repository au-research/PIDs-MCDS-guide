---
type: "summary page"
title: PID Product Manager interview (22 December 2026)
description: An interview with Siobhann McCafferty, ARDC Product Manager for Persistent Identifier Services, giving advice to vendor developers on getting started with the Australian priority PIDs, plus community forums and reference documents.
resource: ../raw/2026-12-22%20PID%20Product%20Manager%20interview.txt
tags: [interview, vendors, implementation, priority-pids, community, maturity]
timestamp: 2026-12-23T12:00:00+11:00
created: 2026-12-23T12:00:00+11:00
---
# PID Product Manager interview (22 December 2026)

This is a transcript of an interview in which Lyle Winton asks Siobhann McCafferty, ARDC Product Manager for Persistent Identifier Services, what advice she would give a vendor developer starting to support persistent identifiers (PIDs). She covers where to start (the national strategy and the five priority PIDs), how disciplines and institutions use PIDs, how products should link to lab notebooks, instruments and storage, why grants and funding are the hardest connection, which communities offer support, and why vendors should watch PIDs beyond the five priorities. The file ends with a list of reference documents and ARDC service pages.

In summary, the advice is to build for the five priority PIDs in the order the national strategy sets out, make the product fit how disciplines and institutions already use them, and let PIDs flow between connected systems, with RAiD as the far end of the maturity model rather than the starting point.

**Sources**:
- [2026-12-22 PID Product Manager interview.txt](../raw/2026-12-22%20PID%20Product%20Manager%20interview.txt)

## Headlines

- **Start with the national strategy to learn the five priority PIDs.** The strategy sets the order of work for a vendor (source: 2026-12-22 PID Product Manager interview.txt). See [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md).
- **Study each PID in its Australian and international context, then ask what the platform must do.** Instruments are the worked example: why and how they are identified, which schemas apply, and whether the product supports bulk upload, machine-to-machine use or only manual entry. See [Vendor Guidance: Getting Started with PIDs](vendor-guidance-getting-started-with-pids.md).
- **Discipline profiles matter because schema weighting changes by discipline.** Geophysics and astronomy treat some optional fields as effectively mandatory, and the humanities and medical research need sensitive data handling built in.
- **ORCID support should integrate with AAF login.** The interviewee advises collecting ORCID iDs and tokens through the Australian login system. See [ORCID](orcid.md).
- **ROR support may need a lookup or a request facility.** Platforms that record institutions or facilities should consider both. See [ROR](ror.md).
- **PIDs should flow through connected systems, but those systems are often not connected.** Examples are research management, ethics, the library, data storage and HPC, plus lab notebooks and instruments. See [PID System Integration and Maturity](pid-system-integration-and-maturity.md).
- **Grants and funding are the most difficult connection, and the interviewee calls them a good lever.** Linking an ARC grant to institutional systems and then to NCRIS facility services has been hard.
- **RAiD sits at the far end of the maturity model.** The interviewee advises organisations not to use RAiD until their PID use and system connections are in order. See [RAiD](raid.md).
- **Several communities offer implementation support.** They include the RDA National PID Strategy Group, PIDINST, i4iOz, RIIGr, CAUDIT and CAUL. See [PID Community Forums and Working Groups](pid-community-forums-and-working-groups.md).
- **Other PIDs such as RRIDs and ARKs are outside the strategy but will matter.** The strategy focuses on "bang for buck", and Canada's list of usable PIDs is a model for international vendors. See [PIDs Beyond the Five Priorities](pids-beyond-the-five-priorities.md).

All statements above are the interviewee's advice or opinion, not established policy, unless a linked page says otherwise.

## Things

- People: Lyle Winton (interviewer); Siobhann McCafferty (ARDC Product Manager for Persistent Identifier Services).
- Organisations and groups: ARDC, AAF (Australian Access Federation), ORCID, ARC, NCRIS facilities, RDA National PID Strategy Group, PIDINST, i4iOz (Identifiers for Instruments in Australia), RIIGr (RAiD Implementers Interest Group), CAUDIT, CAUL.
- Concepts: five priority PIDs, discipline-specific profiles, machine-to-machine integration, maturity model, PID flow between systems.
- Other identifiers named: RRIDs, ARKs.
- Places: Australia (priority PID list), Canada (list of PIDs that may be used).
- Disciplines named: geophysics, astronomy, humanities, medical research.

## Citations

Documents:

- [1] [Australian National PID Action Plan 2026](https://doi.org/10.5281/zenodo.10656275) (label from the interview; the link resolves to the Zenodo record titled "Australian national Persistent Identifier (PID) strategy 2024", published 29 February 2024, which is the same document as the Strategy ingested in this wiki, as versions of one Zenodo record; see [Australian National PID Strategy 2024](australian-national-pid-strategy-2024.md))
- [2] [ARDC Persistent Identifiers Policy](https://ardc.edu.au/resource/ardc-persistent-identifiers-policy/) (interview label: "Australian Persistent Identifier Policy"; page last updated 25 May 2026)
- [3] [The Australian National PID Benchmarking Toolkit](https://doi.org/10.6084/m9.figshare.29281667) (link corrected to https by Lyle Winton; not verified: the original http link returned HTTP 403 when checked, and the redirect address suggests a "Consultation Draft June 2025")
- [4] [PID Value Proposition Resource for Institutions](http://doi.org/10.5281/zenodo.18383259) (Zenodo technical note, published 23 February 2026)
- [5] [PIDs Implementation Guide for Institutions](https://zenodo.org/records/18383351) (Zenodo technical note, published 23 February 2026)
- [6] [PIDs Capability & Maturity Model for Institutions](https://doi.org/10.5281/zenodo.18383425) (Zenodo technical note, published 23 February 2026)
- [7] [Best Practices: PIDs for Instruments (Version 2.0)](https://doi.org/10.5281/zenodo.19843233) (i4iOz; the record shows published 8 April 2026 but created 28 April 2026, so check the date before citing it)
- [8] [Australasian Best Practices: Identifiers for Research Instruments and Facilities](https://doi.org/10.5281/zenodo.19658763) (interview label; the Zenodo record is titled "Australasian Best Practices: Identifiers for Research Organisations and Facilities", version 1.0, published 28 April 2026, editor Siobhann McCafferty)

ARDC service pages:

- [9] [ARDC DataCite DOI Service](https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/)
- [10] [ARDC IGSN Service](https://ardc.edu.au/services/ardc-identifier-services/international-generic-sample-number-service/)
- [11] [ARDC RAiD Service](https://ardc.edu.au/services/ardc-identifier-services/raid-research-activity-identifier-service/)

Link checks were made on 23 December 2026 by fetching each address; see the notes against [1], [3], [7] and [8].

## Content
---

Lyle Winton: As the PID product manager, what advice would you give to a vendor developer on getting started with PIDs, or how to get started [implementing].
Siobhann McCafferty: The first piece of advice would be to look at the PID strategy to know what the five priority PIDs are for Australia currently.
because that's going to give them an order of things to work on.
then to look at how that's being done, Internationally, would also be useful.
How they're being used within Australia, so probably look at… go through the five PIDs and look at, for example, how DOIs are being used in the Australian context, so how their platform can assist that in happening.
So, for example, with instruments is a good example. Why and how are instruments being identified?
What schemas will need to be used by the platform to do that?
How that can link up with other products that are being used for that purpose. For example, do they allow for a bulk upload capacity? Um, do they allow for things to be done on the fly, machine to machine, or is it just going to be manual?
Those things are really important. The next thing I would say is to look at how disciplines are 
using those persistent identifiers. Yeah, because certain platforms are used 
more heavily by certain disciplines. So look at how they are, for example, recording institutions or facilities, 
using ROR.
Do they need some kind of facility for requesting those RORs, perhaps through that platform? Or do they need a lookup capacity?
For ORCIDs, it is wise to look at how 
authorisation and identity is done within Australia, so to examine integrating with AAF.
and collecting the appropriate tokens and ORCID numbers through that kind of login system.
Moving to look at institutions. So to examine how institutions are managing their PIDs and connecting them to other services.
to make sure that their platform will be able to do that.
I can't think of anything else offhand.
Lyle Winton: Pretty good list. So on the discipline side, is that largely just sort of being aware of 
priorities that your customer might have? That sort of thing?
Siobhann McCafferty: Priorities, but also some of the schema 
weighting will change. For example, I'm thinking about geophys folks. They've got a pretty developed 
way of using the schemas and describing things. They're already doing it well. They've got certain things that are not mandatory that they do, 
almost have as mandatory because for their discipline, it's really necessary. So to be able to know what's important for geophys, because they're going to be big users, for astronomy, because they're going to be big users, but also for institutions.
like a plain packaging, and then a discipline-specific kind of way would be really useful.
Lyle Winton: Okay. Right. So it's sort of like discipline specific profiles.
Siobhann McCafferty: Yeah, actually, that's a great way to describe it. Yeah.
As well, for humanities, it's going to be really important that it's got sensitive data stuff built into it there, for medical data as well.
So those kind of profiles will be important.
Lyle Winton: Okay, yeah.  So, you mentioned linking to other products. Is that something that a vendor would already be aware of, the requirement from users to link to other products, or are there things there that they need to be [aware of] where it might be unusual?
Siobhann McCafferty: Some of them will be aware of it, but it's important that 
Vendors [with] their product will be able to link to something like a lab notebook  really easily.
And also to, in some cases, directly to instruments. I'm thinking a lot about instruments for collecting calibration information.
And also linking to, of course, data storage.
And being able to seamlessly have the PIDs flow through those.
Lyle Winton: Okay.  Now, on the ORCID side, you mentioned authentication, identity, and AAF login.
Are there guides out there, or information that people can actually use to get started on that?
Siobhann McCafferty: Yeah, absolutely. If you go to the AAF website, there's heaps of information there, technical and otherwise.
And also the ORCID website.
I've also got a list of links that I'll dump into the chat.
Lyle Winton: I'll get a link for that at the end.
Okay. So you also mentioned how institution PIDs connect to each other.
Lyle Winton: Is that about system-to-system integration, or is it about collecting the right information, or…
Siobhann McCafferty: Both. So, system to system, I'm thinking, around institutions, particularly how research management connects to ethics, which connects to, uh, the library.
Which will often have the publications and sometimes have the storage for things like data sets.
How that might connect up to the 
HPC, so we've got time recorded there, and outputs and inputs for the work that's being done there. There's PIDs that should flow through all of those.
But often those systems are not connected. So yeah, really important.
Lyle Winton: Can I ask then, are there particular areas that you've come across that people struggle with the most or find more tricky in that connecting or knowing what to do.
How do they themselves get a more sophisticated understanding of it?
And or how do they help their clients also actually get a better operational understanding of it? Because presumably it's confusing on both sides, maybe for some issues.
Siobhann McCafferty: Yeah, so grants and funding is probably an area that's been a bit complicated and difficult. So how do you connect up something like an ARC grant to 
the institutional system, which is doing the research management, or the project management, and the internal work that's happening on that. How do you connect that up to 
the services that they're using at an NCRIS facility and also an organisation. So that kind of connectivity has been really difficult.
Lyle Winton: Are RAIDs, in theory, something that sort of solves that?
Siobhann McCafferty: Yeah. If RAIDs are used, that takes a lot of the problems away. But if there's no interconnectivity between the systems, you can't use RAID. So RAID is that kind of far end of the maturity model.
I've said to a lot of organisations, you can't use RAID until you've got your other stuff in line, really.
So you've got to have the organization using the PIDs, but also having the systems lined up so they can flow those through. So RAID would solve a lot of that problem because it would collect the funder, the grant, the people, the details of the project, and potentially any of the data inputs and outputs there, plus all of the 
the research objects.
Lyle Winton: Yeah, so once getting to the level of maturity of RAID, does that mean that we're looking at the connectivity around funding is a particularly 
good way to try and figure out how you can have implemented RAIDs in other things maturely, sort of?
Siobhann McCafferty: Yeah. I think so. I think it's a good lever.
Lyle Winton: Yeah, okay, very good.
I think that's about it. So are there community forums out there for implementers?
Siobhann McCafferty: There are a few. So, good community forums that exist are in RDA, around 
at a policy kind of level, the RDA National PID Strategy Group has a lot of really good information and a lot of connectivity around people doing implementation work.
That also includes the folks who are working on particular PIDs, so there's support within the RDA for instruments from the PIDINST group, also for research hardware, also for software... software as a first class output. 
There's also some good support in there around RAID, although there isn't quite a RAID, working group yet, that will come. So, that's internationally.
Nationally in Australia, we've got i4iOz working on instrument PIDs.
they've got a lot of really good documentation there. Also, the RIIGr group, which is for RAID implementation, so that's really focused on folks doing the work of implementation.
The ORCID community support is quite good. So that's through the AAF and also the PID strategy support. It's not community, but it is a kind of community. It's the more management level. I'd also say CAUDIT and CAUL
count as community support, because there's folks in there in different interest groups who are working on PID-related stuff.
Lyle Winton: Awesome. Okay, that's great.
And I'll ask for a list of manuals and links and reading materials later.
But just wondering, any other thing that's crossed your mind as we've spoken about this that we haven't 
focused on that we need to. Any last thoughts?
Siobhann McCafferty: There's going to be other persistent identifiers outside of the five priority PIDs here. And there are, I'm thinking specifically of what's happening in Canada where they've got not a priority PID list, they've got what PIDs you can use for things.
So they add to it as a persistent identifier becomes more...
mainstream's maybe not the right word... but as it becomes more part of the scholarly community. So, we've got things like RRIDs, which are definitely used in certain disciplines, and are important.
We've got ARKs, we've got some of these things happening in the linked data community. They're really important, but they're not part of our strategy currently, because we're looking at bang for buck.
And I think that's important that anyone working in this area is aware that we know there's other things happening, but we're focusing on this one area so that we can bring that up to a level of maturity.
Lyle Winton: Okay, right. So it might be useful for people, if they're selling products internationally, to look at the Canadian list, for example.
Siobhann McCafferty: Yeah, because those things are going to come online. So, you know, make sure you've got that capacity built in.
Lyle Winton: Okay. Awesome. I think that's about it.

Documents and links:
- [Australian National PID Action Plan 2026](https://doi.org/10.5281/zenodo.10656275)
- [Australian Persistent Identifier Policy](https://ardc.edu.au/resource/ardc-persistent-identifiers-policy/)
- [The Australian National PID Benchmarking Toolkit](http://doi.org/10.6084/m9.figshare.29281667)
- [PID Value Proposition Resource for Institutions](http://doi.org/10.5281/zenodo.18383259)
- [PIDs Implementation Guide for Institutions](https://zenodo.org/records/18383351)
- [PIDs Capability & Maturity Model for Institutions](https://doi.org/10.5281/zenodo.18383425)
- [Best Practices: PIDs for Instruments (Version 2.0)](https://doi.org/10.5281/zenodo.19843233)
- [Australasian Best Practices: Identifiers for Research Instruments and Facilities](https://doi.org/10.5281/zenodo.19658763)

ARDC Docs for users:
- [ARDC Datacite DOI Service home page](https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/)
- [ARDC IGSN Service Home page](https://ardc.edu.au/services/ardc-identifier-services/international-generic-sample-number-service/)
- [ARDC RAiD Service Home page](https://ardc.edu.au/services/ardc-identifier-services/raid-research-activity-identifier-service/)

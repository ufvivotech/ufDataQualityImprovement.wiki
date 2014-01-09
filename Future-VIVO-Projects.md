# Future VIVO Efforts

This Wiki Page is a holding pen for future projects and efforts regarding VIVO at UF and beyond.  We put the issues here rather than in Issues.  Issues are concrete, actionable and desirable.  The items here are speculative and cost/benefit has not bee determined.

## At UF

1. Create research catalog.  Spoke with Melissa about annotation type for ISF.  We will go ahead with our own ontology extensions and match up to ISF when it is available.  Chris has drafted workflow.  Group will reconvene in early April to move the process side along.
1. Visualizations for VIVO data.  Using D3.
1. Reports, biosketches, vitae from VIVO data.
1. Upgrade to VIVO 1.6.  Supports Eagle-i ontology.  Big job, convert all scripts and ingests.
1. Establish provenance for VIVO entities -- grant, org, person, course, paper.  Use W3C prov:
1. Run PMED checks to find additional papers for UF authors.  This could be difficult.  The Harvard interface has a high false positive rate.
1. Write a claiming interface for VIVO papers.  Difficult.
1. Citing Data.  Make sure VIVO is ready to cite data.  Write a help page on citing data.  Promote citing data.  See Micah Altman's 2007 paper on citing data.
1. Ingest the study registry.  Significant effort -- insure ontology, process, click commerce, backlog data.
1. We could get building data from Frank Phillips and create a process for regularly updating building data in VIVO.  This would allow us to tag events and people with building locations.  Buildings should be geo-located.
1. Can we use a query from the USPTO to provide data for VIVO regarding patents issued to UF people? Like papers, patents have an author list that would be managed using authorships. Is the VIVO data model ready for this? We would match to UF people by name, as with papers.
1. Add OCRE to VIVO.  This would enable us to do a thorough and standard job of representing information about human subject studies.  Wait for ISF, it will have considerable new (eagle-I) ontology around human subject studies.
1. Add iCal to VIVO.  This would open up significant opportunities for new apps related to time and event management.  The VIVO date time model is cumbersome and non-standard.  Wait for ISF.
1. Add congratulatory email to authors of new publications in VIVO.  Include opportunity to claim/deny authorship.
1. Patents. Can we use a query from the USPTO to provide data for VIVO regarding patents issued to UF people? Like papers, patents have an author list that would be managed using authorships. Is the VIVO data model ready for this? We would match to UF people by name, as with papers.
1. Ingest references for objects in the institutional repository.  Difficult.  Would relay on name matching as the Institutional Repository does not identify authors using UFID (argh!)  Might need new types for objects to be ingested.  Need to understand API for UFDC.  Significant mapping effort.
1. Convert UF VIVO to UF&Shands theme.  Big job.
1. Explore the possibility of using Oracle database for VIVO.  Use native triple store capability.  Improve capacity, stability and query response time over current implementation on MySQL. 

## Elsewhere

1. Develop NSF proposal for creating adhoc review panels.  With Chris McCarty and Melissa Haendel.
1. Disambiguate PubMed for the CTSA Consortium.  With Dave Eichmann, Melissa Haendel, Eric Bremer, Alex Garcia.
1. Write an R13 for VIVO to sponsor a series of tool hackathons.
1. Open Journal Systems.  Develop a plug-in for OJS that publishes an N3 file in VIVO format of published articles.  Should have notification that new data has been produced.  Create a receiver for such messages that can then fetch the data and add it to an ever growing index of papers produced using OJS.  Next step -- reach out to the presenter at BTPDF from OJS.  Reach out to the leader of OJS who MC met at UNT.
1. Write an R01 for VIVO software maintenance. Talk to Sugrue.
1. Create nanopublications regarding identity.  How does VIVO treat named graphs?  Include Tobias Kuhn hashing method.  Include W3C PROV model.  Inclue ConceptWiki attributes for people (UUID, aka, others).  Include Internet2 levels of assurance.  Prepare for meeting in Barcelona July 12-13.
1. Create a VIVO data marketplace.  We wrote a grant with Jim Hendler and Katy Borner that was not scored by the NIH (too radical).  Recycle this grant to another funding organization.  Sloan?
1. Create identity management service at UF based on UF identity management practices and VIVO.  Work with Ann West and Ken Klingenstein at Internet2, Warren Curry at UF Identity Management.
1. Recycle the NSF SciENCV proposal.  Work with Wally Schafer at NIH and his new counterpart at NSF.  Jon C-R and Melissa Haendel.  Clarify the problem to be solved and the benefit to be gained by US science agencies.
1. VIVO for Florida Medical Schools.  How to move this forward with Mike Good and other deans?  Pilot, funding?  Richard Bookman at Miami?
1. VIVO "same as" work.  How to move this forward?  We want VIVO to treat two object that have a sameAs assertion between them to be treated as a single entity. We tried this on the Jon C-R object at VIVO asserting sameAs the Jon C-R object at Cornell, but VIVO did nothing.
1. Create event handling capabilities for VIVO.  Using a new date time model (see above) compatible with iCal, create interfaces to OutLook that allow for publication of events from OutLook.  From email, write a parser that can proess the email and find the relevant event elements (title, person, location, date time) and publish event in VIVO.
1. Simple VIVO management.  As time allows continue to develop routines and scripts for simple spreadsheet-based data management for VIVO.  Use other opportunities to develop simple VIVO capabilities -- roles/memberships, for example, can be part of the simple VIVO suite of tools.
1. vivotools at Google AppEngine.  As time allows, continue to develop open, accessible tools at Google AppEngine that can be used by any VIVO site.\
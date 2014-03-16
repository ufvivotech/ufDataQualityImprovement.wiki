UF struggled to define the set of UF people who should automatically have profiles in VIVO.  Using a combination of processes, UF VIVO has assembled a large collection (about 52,000) of people identified as “UF Entity,” that is, a person who has one or more known affiliations with the university.

As of this writing, about 32,000 of the 52,000 UF people (foaf:Person and ufVivo:UFEntity) have UFIDs, confirming that the entity in VIVO is associated with a human known to UF.

Here we describe some background on identifying people in the UF environment.  In related pages we will provide rules for who should be in VIVO and who should not.  This page describes actions to be taken to move the state of UF VIVO toward a “clean” collection of appropriate UF people.

# UFID and VIVO

UF assigns UFIDs (8 digit, unique, persistent, random) to all persons doing business with UF.  This includes all employees, students, consultants, affiliates, past and present.  To date, UF has assigned 1.8 million UFIDs.  The presence or absence of a UFID associated with a particular person has no bearing on whether a person should or should not be in UF VIVO.  While *most* of the UF people in VIVO will have UFIDs, it is not required for a person to have a UFID to be a UF person in VIVO.

The UF Directory is the creator and repository of UFIDs.  UF creates a UFID *before* the person can be a student, an employee or have any other business relationship with UF.

UF business processes require the presence of a UFID.  UF people in VIVO who do not have a UFID assertion will not benefit from automated updating of their facts by UF business processes.  But a UFID is not required to assert a person is a UFEntity.

# What UF people should be in UF VIVO?

See the article [Who should be in VIVO] regarding rules for inclusion and exclusion of UF people from VIVO.  All manual and automated processes must follow these rules.

# Who is in VIVO?

The current (Nov 2013) UF VIVO contains many people should not be in VIVO.  With the new person ingest(Sept 2013) the right people are being added to VIVO on a weekly basis.  The actions below will be taken to reconcile VIVO with university expectations:

1. **Completed** Remove incorrect working titles from profiles.  University machine-generated working titles are very inaccurate.  They are prominently displayed in VIVO.  Working titles of STUDENT, OPS and CUSTODIAL are generating intense concern that VIVO contains the wrong people.  VIVO does contain the wrong people, but not to the extent indicated by the working titles.  By removing all machine generated working titles, we can insure that if a working title is incorrect, it is at least a title created by the bearer.
1. Inspect and repair all ingests that create UF people:
    * **Completed** Person ingest creates people, marks people as current, updates contact and position information, implements university privacy practices.
    * **In progress** Grant ingest will not create people.  Investigators always have a UFID and will be added by the person ingest.
    * **Completed** Course ingest does not create people.  Instructors always have a UFID and are added by the person ingest.
    * **Completed** Paper ingest creates authors.  Authors may or not have UFID.  If the indexing service indicates that the author is at UF, the paper ingest will 1) add the paper to a person if there is only one person with that name at UF, 2) add a person if there is no one with the name at UF.  This is known as a UF author "stub" -- we don't know much about the person other than their name and that they wrote a paper.  We could ask one of the other authors on the paper to identify the unknown author. 3) IF multiple people at UF have the same name as the author of the paper, a "disambiguation list" of options is produced by the paper ingest.  This list is reviewed manually and the appropriate author is selected.
1. **Completed** Stop the directory harvest from creating people.  The directory does not contain sufficient information to determine if a person is appropriate to add to VIVO.  The directory harvest has been retired.
1. **Completed** Create a new [Person Ingest] (python-based) that will use HR records from the enterprise data warehouse to create a list of people who should be in VIVO based on the aforementioned rules.
1. **Completed** Develop an ontology extension for distinguishing people who do not have a current UF affiliation from those that do.
1. Develop an ontology extension to indicate that a person has been manually added (manually added persons have a record on file indicting that they wish to be added).  Some people will be in VIVO because they have asked.  *Everyone* in VIVO must have an indication of *why* they are in VIVO – automatically ingested by policy, or added by manual process following their request to be added.
1. **Completed** Using HR data and the ontology extension, mark each person as currently affiliated or not.
1. Using the HR data, remove all people who should not be in VIVO, preserving those who were manually added and for which permission has been obtained and is on file.


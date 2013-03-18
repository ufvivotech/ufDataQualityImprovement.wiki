# Ingest Grants

UF VIVO gets its grant data from the Division of Sponsored Research.  "Grants" in VIVO are actually awards, signified by distinct PeopleSoft contract numbers. 

# Grant entities

DSR data contains many "rows" for any particular VIVO grant.  The grant ingest aggregates and selects rows as needed to represent the objects of interest for VIVO.  Multiple years, non-competitive renewals, no-cost extensions and other accounting details are not represented in VIVO. Each award is represented once.

*Note:  There is significant work to do with DSR and Alicia and James, and to be signed off on by Mike, to appropriately aggregate the DSR rows to single rows representing VIVO grant entities.*

Each grant has a type as defined by UF Division of Sponsored Research.  Types are *to be determined by working with DSR* :

1. ResearchGrant -- traditional grants to fund research 
1. TrainingGrant -- grants to fund training 
1. Contract -- grants to perform specific work 
1. Other -- other grants

# Grant attributes

Each grant in VIVO has the following attributes:

1. Title
1. Award amount
1. UF grant type
1. Start date
1. End date
1. PeopleSoft contract number
1. Funding agency award number
1. Harvest process name
1. Harvest process date time

# Additional assertions created by the grant ingest

The grant ingest creates a bi-directional relationship between the grant and the department administering the grant.

The grant ingest creates a bi-directional relationship between the grant and the funding organization for the grant.

# Other entities created by the grant ingest 

If the funding organization does not exist, the organization is created.  The ingest uses the UF DSR SponsorID as a unique identifier for the funding organization.  Funding organizations are typed FundingOrganization and reported by the ingest.  Manual effort is used to further type the funding organization as a university, federal agency, company, foundation, etc.  DSR occasionally uses the different sponsor IDS for the same organization.  In this case, manual disambiguation of organizations is required.  The ingest software lists organizations to be created.

The grant ingest creates bi-directional relations to the principal investigator, co-principal investigator (if any) and other people associated with the award, if any. The ingest ***does not*** create new people.  The HR-based [people ingest]() insures that people are already in VIVO before the grant ingest runs.

# Current State

UF VIVO had been using an old Harvester-based ingest that does not map the rows in the DSR data to the objects in VIVO correctly.  The ingest suffers from some very poor operational characteristics -- on multiple occasions it has incorrectly determined organization matches causing duplicates.  These duplicates (2,000 of 11,000) are being laboriously removed/merged by hand.  It also duplicated all principal investigator role assertions leading to 19,000 role assertions that had to be removed.  The ingest is currently turned off due to concerns about its creation of people objects without maintenance of UF privacy flags and its erratic operational behavior.

A new python-based ingest will be developed that will perform as described.  As with other new UF ingests, it will use a database created for VIVO on a regular basis that pre-processes university enterprise data.

# Ingest directory attributes

The UF directory is the authoritative source for UFIDs for UF people.  Directory processes assign and maintain UFIDs and the association of  UFIDs to actual people. UF business processes -- grant processing, teaching and learning, employment, and other administrative functions -- all rely on UFID to uniquely identify people associated with UF.

The directory also contains contact information and the "home department" for each person.

## Entities

The directory ingest does not create new entities.  It merely updates attributes for people already in UF VIVO.  See below.

## Attributes

The directory ingest maintains the following attributes using [Five Case Logic]().

1. The UF directory name is put in the VIVO person label.
1. Working title.  This is cosmetically enhanced from university supplied values.  Working titles of STUDENT, OPS and CUSTODIAL are suppressed, as we have found these are often incorrect.  If a person supplies a mixed case working title, it is used in UF VIVO without cosmetic enhancement.
1. Business phone
1. Business email
1. Harvest name
1. Harvest date time

Note:  The person ingest controls UFID, Person type (faculty, postdoc, etc) and positions.

Note: Other person attributes (overview, research interests, etc) are editable by the individual.

Note:  Publications, grants and courses are maintained by their respective ingests.

## Relationships

The directory ingest maintains the bi-directional home department relationship.

Home department is a UF concept.  It is UF's answer to the question "what department is this person in?"  The question is ill-defined,as is UF's answer.  The algorithm, used by UF is arcane, but appears to work from a practical point of view for almost all staffing for approximately 98% of the faculty.

Home department is *not* the “the department I sit in”, nor is it “the department that manages me”, nor is it “the department that pays me” nor is it “the department of my tenure." Although it may be.

Faculty with concerns about their home department may contact university identity management services.

## Current State

The directory ingest is currently turned off, pending privacy concerns for the maintenance of UF privacy flags.  Previously,the directory ingest was the primary means for adding people to VIVO. W recently determined that directory affiliations were insufficient for determining VIVO person type and insufficiently granular for keeping unnecessary people out of VIVO.  See [Who Should be in VIVO]().  When retooled and relaunched, the directory ingest will update attributes only.  It will not add any people to VIVO.  People ingest will be done by a new HR-based process that will have the necessarily granularity.
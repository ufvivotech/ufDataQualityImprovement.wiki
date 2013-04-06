# Person Ingest

## Background

UF VIVO has based its people ingest on directory information.  We have recently (March 2013) determined that the directory does not have sufficient information to determine if a person should be in VIVO.  See [Who Should be in VIVO](https://github.com/ufvivotech/ufDataQualityImprovement/wiki/Who-Should-Be-in-VIVO).  As a result, a new person ingest, described here, will be built, based on HR data.  Additional ingests -- DSR, papers, courses -- all add UF people and will be examined for consistency with the process here.

## Business Process

We will develop a business process to add, remove, mark people as former/current each day.  

A draft process for discussion is below.

1.	HR data is produced each day.  This data has a complete list of people with their UFIDs that meet the criteria for automated inclusion, as well as sufficient additional information (see below) to add people to VIVO as necessary, along with at least one position (note: the criteria for automated inclusion require that the person have a qualifying position at UF).  See [Who Should Be in VIVO](https://github.com/ufvivotech/ufDataQualityImprovement/wiki/Who-Should-Be-in-VIVO).
2.	Person-ingest.py is run every day on the HR data to generate a report of who will be added, who will be marked as current/former, and who should be removed.
3.	The recommendations of person-ingest.py are reviewed by the data steward or designate.  If there are issues, they are discussed at a VIVO team meeting.  If there are no issues, the addition and subtraction RDF produced by person-ingest.py is applied to Dev.  If there are issues, they are noted in github and discussed with the VIVO team.  If there are no issues, proceed.
4.	The addition and subtraction RDF is applied to production.  If there are issues they are entered into GitHub to be discussed with the team.  The report is sent to the team with a note regarding whether an issue was generated.

## Technical Process
The list of people with UFID in VIVO is compared to the HR list of people who should be in VIVO.  There are three cases:

1.	The person is on both lists.  The status of affiliation must be checked and updated as needed.  Position information must be added as needed.  Other attributes (see below) should be updated using [Five Case Logic].
2.	The person is on the HR list and not in VIVO.  In this case, a new person will be added.  The following will be asserted:
    1.	Name parts -- first, middle, last
    2.	Label (last, comma, space, first, space, middle initial)
    3.	Working title
    4.	Home department
    5.	Business phone
    6.	Business email
    7.	UFID
    8.	Harvest name
    9.	Harvest time
    10.	One position that provides additional information regarding the reason the person was ingested
        1.	HR title
        2.	Department
        3.	Start date
        4.	End date
    11.	Status of affiliation with the university -- current/former
1.	The person is in VIVO and not on the HR list.  There are two cases:
    1.	The person should be left in VIVO and currentPerson is removed.  Contact info is removed.  At the moment it is not clear what additional data in VIVO would allow us to determine that we are in this case.  We know HR data can be unreliable.  It is possible that people are removed from the HR data under circumstances not amenable to VIVO processing.  We will need to monitor this case and determine how best to proceed.
    1.	The person should be removed from VIVO. At the outset, we expect to find a large number of people who should never have been in VIVO.  These people can be safely removed.  As the people ingest process proceeds, we should quickly end up in a reconciled situation with HR data and it should be rare that a person would need to be removed by the Person-ingest.py.  But this case will need to be *carefully* studied to make sure that people are being removed properly. *Not clear at this time if we will remove people using the person-ingest.  It is more likely that we will have a separate process that can be run to identify people to be removed and remove after manual review and approval.*
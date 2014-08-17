VIVO has all faculty of the university.  As faculty are hired, VIVO profiles should be created.  The people ingest process creates new people in VIVO as they paid.  Faculty should always be added as soon as possible.  The department, and the faculty member, should agree when the person is to be added.  We add all new faculty as a service to the departments and colleges.

## Adding a Faculty Member before Person Ingest

Follow the procedure in [Adding a Person to VIVO](https://github.com/ufvivotech/ufDataQualityImprovement/wiki/Adding-a-UF-person-to-VIVO).  Be sure to include UFID, Home Department, Faculty type.

## Completing a Faculty Member's Profile

Whether the faculty member was originally added by person ingest, or originally added by the process above, the steps below should be followed to complete the faculty member's profile.

1. Add papers.
    1. Obtain a list of the faculty member's publications -- from their CV preferably.
    1. Look up each paper in PubMed, create a single column spreadsheet of the pmid.
    1. Run add_pubmed.py to add the publications to VIVO
1. Add grants, courses taught, and previous positions from the CV
1. Add education and service to the profession from CV
1. Ask the faculty member for eRACommonsID, ORCID, geographic focus (if any), photo, research interests.  Enter these.
1. Run a bisoketch to confirm that all elements are appearing as expected.  Fix any data issues.
1. Confirm profile with faculty member.

Adding a new faculty member to VIVO can be time consuming.  Even with the add_pubmed process for papers, a full new profile can take more than a day to enter.  Faculty appreciate the effort you are making on their behalf.  The university greatly appreciates the data that has been created regarding it's faculty.
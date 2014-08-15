dChecker is a script that runs SPARQL queries.  The queries check vaious data integrity concepts in the VIVO triple store.  For example, every person with a display name should have corresponding name parts -- first, middle and last name.  A SPARQL query checks to see that the count of people with display names that do not have name parts is zero.  All SPARQL queries in dchecker are designed to produce zero as the preferred answer.  

dchecker is run each day and the results are mailed to a list.  The dchecker output is reviewed and corrective action taken.  A sample dchecker email is shown below:  

    VIVO Data Quality report for 2014-08-14 02:00:01.915171
    0		UFPD organization for position
    0		ACS as home dept for person
    0		ACS organization for position
    0		UF organizations with multiple labels
    0		non UF organizations with more than one label
    0		UFPD as home dept for person
    0		Duplicated deptIDs
    0		Missing person in position
    0		Authorships not linked to authors
    0		person with home dept of ACS
    0		position in UFPD
    0		person with home dept of UFPD
    0		Information resources not linked to Authorships
    0 		Duplicated UFIDs
    0		Missing organization for position
    0 		Duplicated Gatorlinks
    1		UF people with display name but no last name   
			http://vivo.ufl.edu/individual/n2108601574
    0		position in ACS


## Process

1. dchecker runs overnight accordingly to a fixed schedule.  The results are emailed.
1. Check for the email.  No email?  contact the system staff.
1. Review the email. 
1. Correct each non-zero entry by making appropriate edits in VIVO.

## Notes

1.  For many errors, dchecker provides a URI for the entity involved.  This makes it very convenient to clean up the error.
1. Removing positions, papers, grants and other complex entities from VIVO results in unconnected entities in VIVO. These are common.  When people delete positions, they are typically just deleting the connection of the position to the person.  he position and its assertions remain in the triple sore.  dchecker finds and reports these.  Deleting the position corrects the problem.

 
dChecker is a script that runs SPARQL queries.  The queries check vaious data integrity concepts in the VIVO triple store.  For example, every person with a display name should have corresponding name parts -- first, middle and last name.  A SPARQL query checks to see that the count of people with display names that do not have name parts is zero.  All SPARQL queries in dchecker are designed to produce zero as the preferred answer.  

dchecker is run each day and the results are mailed to a list.  The dchecker output is reviewed and corrective action taken.  A sample dchecker email is shown below:

## Process

1. dchecker runs overnight accordingly to a fixed schedule.  The results are emailed.
1. Check for the email.  No email?  contact the system staff.
1. Review the email. 
1. Correct each non-zero entry by making appropriate edits in VIVO.

## Notes

1. Removing positions, papers, grants and other complex entities from VIVO results in unconnected entities in VIVO. These are common.  When people delete positions, they are typically just deleting the connection of the position to the person.  he position and its assertions remain in the triple sore.  dchecker finds and reports these.  Deleting the position corrects the problem.

 
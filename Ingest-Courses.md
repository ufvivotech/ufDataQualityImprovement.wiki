# Ingest Courses

UF VIVO uses data from the enterprise data warehouse regarding courses taught each academic term.  UF distinguishes between a course and a course section.  Courses taught are ingested following each term.

Course ingest uses Harvester technology.

## Entities

Academic term.  These are created by hand.  The academic term must be present in VIVO before the course ingest can be run.

Course.  A course is an abstract entity representing an entry in the course catalog, and potentially participating in a curriculum requirement.

Course section.  A course section is an instance of a course taught by a particular instructor in a specific academic term.

Instructor.  If the ingest can not find the instructor in VIVO, a new UF Person will be created.

## Attributes

Each academic term has

1. A label containing the name of the academic term 1. A date time interval.
1. A type of academic term
1. The university designation of the academic term which consists of the two digit year follow by the two digit month of the term start.  fall 2012 is 1208.

Each course has

1. A label contains the popular name of the course 1. Web page, whic in turn links to the course page at the Registrar's web site.
1. A common course number.  The State University System of the State of Florida uses common course numbering across the system.  Common course numbers have the form xxx1111 where the first three characters designate the discipline and that last four digits represent the course in that discipline.  So for example, ENC1101 is freshman composition.  Common course numbers provide unique identifiers for courses.  When the State has not issued a common course number, UF business practice is to create a temporary "out of sequence" common course number.  These courses may eventually receive common course numbers in the future.
1. Harvester name
1. Date time of harvest.

Course sections have

1. An automatically generated label consisting of term, course name and course section Id.
1. A course section I'd.  These are unique over an academic term.
1. Harvest name
1. Harvest date time.

Instructor.  Instructors are added if the UFID for the instructor as provided by the registrar can not be found.


1. Name
1. Name parts
1. UFID
1. UF Entity, foaf:Person

## Relationships

Each course section is associated in a bi-directional relationship to the term in which it is taught.

Each course section is associated in a bi-directional relationship to the instructor or instructors of record for the course section.

Each course section is associated in a bi-directional relationship with its associated course.

## Other entities created by the course ingest

Instructor.  The course ingest may find that the instructor is not already in VIVO.  This is quite common.  Graduate students are not entered by default in UF VIVO.  Instructors are always entered.  The course data contains the UFIDs, so instructors are created with UFIDS.  Attributes include:

1. Label.  The name supplied by the course ingest is the name of the instructor as supplied by the registrar.  This should always be replaced by the directory name known to the directory ingest.
1. UFID.
1. Privacy flag set to Yes.

Note that the course ingest does not provide home department, nor contact information.  These attributes should be supplied from the directory.  As currently implemented, instructors created by the course ingest have very little data.  No positions are created and they have no working title. A subsequent process may be needed to retrieve these elements for newly added instructors.

## Current State

The course ingest has performed well.  All courses and course sections back to 2008 are present in VIVO.  We are unable to go further back to due to a “gap” in the Office of the University Registrar's data.  They misplaced a semester's worth of data.  Rather than show the gap in VIVO, we prefer to have complete data following the gap.

The course ingest should be run by hand approximately three months after the end of each semester.  So, for example, the fall semester courses might be loaded in April.  This is to give the university time to create final records for the sections offered and the instructors of each.  VIVO is loaded once per semester.  We do not update data automatically based on changes in the Registrar's data.  As a result, rare inaccuracies may appear in the VIVO data.  Should these become an issue for any individual, the VIVO team is happy to perform the manual edits necessary to correct the problem.

After discussion with the Registrar's office, the new academic term can be added, and the harvest run to add the entities, attributes and relationships previously described.

Courses for spring, summer and fall of 2012 have been added to VIVO.  The course ingest is capable of creating new instructor entities and minor modifications will be needed to the ingest to insure that privacy flags are handled properly.
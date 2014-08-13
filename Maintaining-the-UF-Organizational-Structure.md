## Background
VIVO supports the concept of an organization.  An organization can have organizations within itself, leading the concept of an organizational chart. An organization can have more than one parent organization.  Organizations have one or more types, such as college, department, committee, or program.

UF organizations are those organizations which can be considered organizations within UF or a UF organization. 

Not all UF organizations are represented in UF VIVO.  See Expectations, below.

VIVO may contain organizations that no longer exist, such as the College of Architecture.  It is often necessary to have these organizations in VIVO to express facts about a person's work history.  Such organizations have successor organizations.

## Department IDs
UF supports the concept of a department ID or Deptid.  Unfortunately, Deptid, is actually an accounting concept, not strictly and organizational concept.  One department can have many deptids.  Deptids can be associated with non-organizational units -- trucks, facilities, and others.  UF has currently assigned more than 4500 deptids.  Just over 900 UF organizations are represented in VIVO.  Many organizations have more than one deptid and many UF organizations in VIVO have no deptid.

The SPARQL query below lists the UF organizations alphabetically with a count of the number of deptids of each:

	# 
	# List the UF orgs in alphabetical order by name with a count of deptids for each
	#
	SELECT ?uri (SAMPLE(DISTINCT ?xlabel) AS ?label) (COUNT(DISTINCT ?d) as ?ndeptid)
	WHERE {
	  ?uri a foaf:Organization .
	  ?uri a ufVivo:UFEntity .
	  ?uri rdfs:label ?xlabel .
	  OPTIONAL {?uri ufVivo:deptID ?d .}
	}
	GROUP BY ?uri
	ORDER BY ?label
	
Output of this query is not included here.

The SPARQL query below counts the number of deptids on each UF organization and makes a frequency table of the number of organizations that have zero, one, two, and so on, number of deptids.

	# 
	# Make a frequency table of the number of Orgs having various numbers of deptids
	#
	SELECT ?ndeptid (COUNT(DISTINCT ?uri) AS ?nuri)
	WHERE {
	   {
	   SELECT ?uri (SAMPLE(DISTINCT ?xlabel) AS ?label) (COUNT(DISTINCT ?d) as ?ndeptid)
	   WHERE {
		 ?uri a foaf:Organization .
		 ?uri a ufVivo:UFEntity .
		 ?uri rdfs:label ?xlabel .
		 OPTIONAL {?uri ufVivo:deptID ?d .}
	   }
	   GROUP BY ?uri
	   ORDER BY ?label
	   }
	}
	GROUP BY ?ndeptid
	ORDER BY ?ndeptid
	
The output of the query is shown in the table below, which shows the number of deptids and the number of organizations with that number of deptids.  For example, at one end of the table, we see there is one organization with 79 deptids.  At the other ends, 287 organizations do not have a deptid at all.

	#D	#Orgs
	 0    287
	 1    327
	 2    128
	 3     47
	 4     21
	 5     19
	 6     12
	 7     10
	 8      5
	 9      7
	10      5
	11      4
	12      7
	13      4
	14      1
	15      3
	16      3
	17      3
	18      1
	19      1
	20      1
	22      3
	23      2
	27      1
	30      3
	34      1
	37      1
	71      1
	79      1

# org_check

org_check is a utility which should be run at least once each month to insure that deptids are being properly attributed to UF organizational units.  org_check compares a list of university deptids to the deptids in VIVO and brings VIVO up to date as necessary be generating ADD RDF for VIVO.

See the [README](https://github.com/mconlon17/vivo-org-check/blob/master/README.md) for more information and a process for running org_check.
	
# Types of organizations

VIVO contains many types of organizations.  UF VIVO should contain all "High level" organizations and all organizational structure required to represent the high level organizations.  Every effort is made to insure that VIVO is complete with respect to high level organizations.

The query below counts the number of UF organizations by type:

	# 
	# Make a frequency table of the number of orgs of each type at UF
	#
	   SELECT (COUNT(DISTINCT ?uri) AS ?nuri) ?xtype
	   WHERE {
		 ?uri a foaf:Organization .
		 ?uri a ufVivo:UFEntity .
		 ?uri a ?xtype .
	   }
	   GROUP BY ?xtype
	   ORDER BY DESC(?nuri)

The result of the query is shown below.  Semantic web types (Thing, Agent) have been removed.  

	235  Department
	205  Center
	140  Academic Department
	 88  Program
	 72  Extension Unit
	 67  Clinical Organization
	 61  Laboratory
	 45  Division
	 43  Core Laboratory
	 41  Institute
	 19  School
	 18  Library
	 16  College
	 16  Committee
	  8  Hospital
	  5  Foundation
	  5  Student Organization
	  4  Company
	  3  Administrative Unit
	  3  Association
	  3  Museum
	  2  Funding Organization
	  2  Publisher
	  2  Team
	  1  Non Governmental Organization
	  1  Consortium
	  1  Research Organization
	  1  University


The high level organization types are listed below.

1. College. UF has 16 colleges.
1. University.  The UF organizational structure contains one UF organization with type University -- The University of Florida. It is the root node for the UF organizational hierarchy.  All UF organizations can be found by starting at the University organization and following "Organization within" assertions.
1. Department.  Either academic or non-academic.  The J. Wayne Reitz Union is an example of a non-academic department.
1. Academic Department.  UF does not maintain a public list of its academic departments.  The academic departments in VIVO are discovered by reading college web sites.
1. Administrative Unit.  This type is used to designate place holders required to express the university's structure as typically communicated.  The UF Health Science Center is an example of an Administrative unit.
1. Center. Includes both official centers and non-official centers.
1. Institute. Includes both offical institutes and non-official institutes.
1. School. Several colleges have high-level sub organizations called schools.  The School of Accounting is part of the Warrington College of Business, for example.
1. Extension Unit. IFAS and Veterinary Medicine have agricultural extension units.  IFAS and Veterinary Medicine provide the lists of extension units.
1. Library. The university has several libraries as part of the Smathers system.  The Smathers library provides the list of university libraries.
1. Foundation. The university has several foundations.  These are listed in the University's annual financial report.
1. Core Laboratory. The list of core laboratories has been developed for VIVO by comparing several university web sites, and vetting the list with the Office of Research and the Dean's Office in the College of Medicine. 
1. Division. Several departments have formalized divisions as described in the deptids and their web sites.
1. Clinical Organization.  UF Health consists of a number of clinical organizations in Gainesville, Jacksonville and around the state.  The lists of clinical organizations is determined by reading UF Health web sites. 
1. Hospital.  UF Health owns several hospitals as determined by reading UF Health web sites.  Hospitals partially owned by affiliated entities not included.
1. Museum.  UF has several museums.  These are discovered by exploring UF web sites.
1. Company. UF owns several companies as described in the annual UF Financial Report.
1. Research Organization.  In very rare cases, an organization may be conducting research, or responsible for research, but it is not a center, institute, or other entity typical of research.

VIVO contains many other organizations.  No effort is made to insure VIVO contains a complete list of these organizations.  Organizations in this group are added as needed to represent assertions on employee profiles.  For example, if an employee profile states that they served as the chair of a committee, then the committee is added to VIVO and the person's profile shows them as the chair with a date range.

Additional organization types are listed below.  In each case, the organization is included in VIVO if it is referenced on one or more employee profiles.

1. Program
1. Committee
1. Laboratory
1. Association
1. Publisher
1. Non Governmental Organization
1. Student Organization
1. Team
1. Consortium

## Expectations

The following are general expectations of UF organizations in VIVO.

Many UF organizations have employees, but this is not required.  All employees of the university have a home department. The home department is always a UF organization.

Many UF organizations have deptids, but this is not required.

All "high level" UF organizations should be in VIVO -- all colleges, departments, academic departments, libraries, museums, institutes, clinical organizations and centers.  See list above.

All UF organizations referred to by any UF employee on their profile will be in VIVO -- committees, programs, student organizations, and many more. These organizations will only be in VIVO if they are referred to on a person's profile.  UF VIVO does not contain all committees, all student organizations, all programs.  See list above.

## Automated processes

*No automated processes create UF organizations.*

*All UF organizations are entered and edited manually.*

The grant ingest will create funding agencies, but none of these are UF organizations.

The person ingest will attempt to associate each person with a home department by matching on deptid.  If deptid can not be found in VIVO,  an exception list is created, and reviewed by data managers to determine how best to proceed. See as needed by ingests below.

The course ingest does not create departments.

The paper ingest creates authors, but does not associate them with home departments, nor does the paper ingest create UF organizations.

Other ingests -- books, roles -- do not create UF organizations. 

## Manual Processes

1. As needed by ingests.  As described previously, the person ingest attempts to locate people in departments by matching on deptid.  If the deptid can not be found, a note is made in the exception list of the ingest and the person is not added.  A data manager should review the exception is and for each deptid, determine if the deptid is for an organization new to VIVO, or if the deptid should be added to an existing organization.  VIVO does not attempt to model all sub structure of all organizations.  Typically, a department is represented at a high level.  Sub structure would be needed as organizations if the sub structures are well known across the university with their own identity, web presence, services and programs.  Core laboratories are represented as units within departments.  Minor administrative divisions are typically not represented.  For example, the Chemistry department has a fiscal office, as do many other major academic departments.  The deptid for the fiscal office can be associated with the Chemistry department.  No sub structure is needed.  A core facility in the Chemistry department that is used by others and may be known across the university would be created as a UF organization in VIVO, assigned its deptid and asserted to be an organization within the department of chemistry.  When all deptids have been added to VIVO, either attached to new or existing organizations, then the person ingest can be re run and all deptids will be found, and all people added properly.
1. In response to official University memo.  The university regularly announces the creation of new organizational units.  New institutes, new centers, new non-academic departments and even new academic departments are created regularly. As administrative memos appear, the announced organizations are added to VIVO.  Deptids can be added as needed by ingests, or added from a review of the deptid list.
1. As discovered through deptid check.  Every three months, the VIVO data managers conduct a manual review of the deptids, creating a correspondence list of the deptids found in VIVO with the deptids of the university.  All deptids in VIVO should be found on the university list of deptids.  If a deptid is found that is not on the university list, it can be removed from VIVO.  Many deptids will be found that are not in VIVO.  If these deptids are associated with high level  organizations not currently in VIVO, the high level organizations should be added.  This provides a double check against the administrative memos -- it is possible that organizations are created without announcement.  They will be found through the deptid check.
1. Merged as needed from self-edit entries.  Self-editors may create new organizations that are duplicates of existing UF organizations.  For example, a self-editor may not find the College of Pharmacy, and proceed to create a duplicate organization called "College of Pharmacy."  VIVO data managers routinely review the logs to see which organizations have been created manually and determine if the organizations are duplicates of organizations already in VIVO.  When duplicates are found, they are merged.
1. Review of structure.  The VIVO data management team is developing review processes for engaging the colleges, departments and others in review of the organizational structure.
1. Review of additional materials.  Web sites, the annual financial report, institutional research organizational charts, official lists of centers and institutes are reviewed on a regular basis and compared to VIVO data.  Organizations are added or retired as needed.

## Data integrity and completeness

VIVO makes no claim of completeness for UF organizations, except at the high level.

For each UF organization, we do expect to have a parent organization, a complete and accurate name, and designation as a UF Entity.

Optional elements include a photo, a web site address, deptid(s), text overview, phone, email address, and mailing address.

The SPARQL query below is run regularly to review data for UF organizations.  Missing data elements are identified and added.

	# List the UF orgs with useful summary attributes – counts of labels (should be 1, must not be zero),
	# types (from most specific type), parents (must not be zero, except for the University of Florida, rarely
	# not equal to 1), images (often zero, sometimes 1, should not be more than 1), web pages (often zero,
	# often 1, rarely more than one), sponsorid (often zero, sometyimes 1, rarely more than 1), 
	# deptid (if zero, the entity can have no people or grants or positions attached to it by automated processes)
	# Only orgs marked UF Entity are included.
	# Orgs with successors (that is obsolete orgs) are excluded
	# Note:  vitro prefix has been renamed vitro1 and vitro2 to distinguish the two vitro name spaces
	PREFIX vitro1: <http://vitro.mannlib.cornell.edu/ns/vitro/0.7#>
	PREFIX vitro2: <http://vitro.mannlib.cornell.edu/ns/vitro/public#>
	SELECT (COUNT(DISTINCT ?label) AS ?clabel) (SAMPLE(DISTINCT ?label) AS ?slabel) 
		(COUNT(DISTINCT ?type) AS ?ctype)  (MAX(DISTINCT ?type) AS ?stype) (COUNT(DISTINCT ?parent) AS ?parent)
		(SAMPLE(DISTINCT ?parent) AS ?sparent) (COUNT(DISTINCT ?image) AS ?cimage)  (SAMPLE(DISTINCT ?image) AS ?simage) 
		(COUNT(DISTINCT ?webpage) AS ?cwebpage)  (SAMPLE(DISTINCT ?webpage) AS ?swebpage) 
		(COUNT(DISTINCT ?sponsor) AS ?csponsor)  (SAMPLE(DISTINCT ?sponsor) AS ?ssponsor)
		(COUNT(DISTINCT ?deptid) AS ?cdeptid)  (MIN(DISTINCT ?deptid) AS ?sdeptid) ?x
	WHERE {
	?x a foaf:Organization .
	?x a ufVivo:UFEntity .
	OPTIONAL {?x vitro1:mostSpecificType ?type .}
	OPTIONAL {?x vivo:subOrganizationWithin ?parent .}
	OPTIONAL {?x vitro2:mainImage ?image . }
	OPTIONAL {?x rdfs:label ?label .}
	OPTIONAL {?x vivo:webpage ?webpage .}
	OPTIONAL {?x ufVivo:sponsorID ?sponsor .}
	OPTIONAL {?x ufVivo:deptID ?deptid .}
	OPTIONAL {?x vivo:hasSuccessorOrganization ?successor .}
	FILTER (!bound(?successor))
	}
	GROUP BY ?x


## Future data

Organizations could be geo-located.  This would be particularly useful for extension units and clinical organizations and would provide data for UF impact across the state.  Geo-locating academic departments and other units could provide for way finding via VIVO.

Some data for organizations could be computed nightly and updated in VIVO.  Rather than performing SPARQL queries in real-time, nightly jobs could provide summaries at the organizational level regarding number of employees, number and dollar amounts of grant awards by year, and other metrics.

## How to Enter a UF Organization

1. In Site Admin, click on Add entity and pull down to the type of entity to be created (department, division, program, etc)
1. Enter the name of the entity.  UF departments are named with just the discipline name:
    * UF Department of Chemistry is incorrect
    * Department of Chemistry is incorrect
    * Chemistry, Department of is incorrect
    * Chemistry _is correct_
1. On the page of the entity, add a web page for the entity pointing at the entity's web page on the web.
1. Add an "organization Within assertion.  Click on the "+" sign under Organization Within.  On the subsequent page select an existing UF organization as the "parent" of the new organization.  Every UF organization has a parent -- an organization it reports to.  If you are unsure about the parent _do not guess_, post the question as an issue in GitHub
1. Add a UF Entity assertion.  All UF Organizations must have a UF entity assertion.  Click on Edit  this Individual, find the existing type assertions listed on the left.  Click on Add, select ufVivo:UFEntity from the available type assertions.  Select OK.  
1. Optional.  Add a department ID (deptid).  Deptid is an 8 digit number assigned to every UF organization that has budget and/or has people assigned to it.  If you do not assign a deptid, the organization will never be the home department for people.  An entity can have more than one deptid.
1. Optional.  Add additional attributes regarding the organization -- web site address, photo, email, phone, mailing address, text description.

*Note:* Until a deptid is added to the organization, no people will be associated with the organization and no grant award can be associated with the organization.  

## How to retire a UF organization

From time to time, we may become aware of an organization that no longer exists. Follow the procedure below:

1. Confirm from a reputable source that the organization no longer exists.
1. Confirm that the organization has no employees.  The person ingest automatically moves people to current home departments.  If the organization still has current employees, it is not ready to be retired.
1. Determine the successor organization of the organization to be retired.  In many cases, the organization is being restructured and the new organization is entered into VIVO and the old organization has the new organization marked as its successor.  When organizations are disbanded entirely, it may be appropriate to mark the old parent as the successor.
1. Edit the retired organization and enter its successor organization.  The successor organization must be a current UF organization.
1. Remove the web page entry of the retired organization. 
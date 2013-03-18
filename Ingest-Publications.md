# Ingest publications

Publications are added to VIVO using a bibtex-based ingest process.  Bibtex for papers by UF authors are added to VIVO each week.  Approximately 6,000 publications are added to UF VIVO each year.  In describing the ingest, we use the term publication, paper, and information resource interchangeably.  The actual type of the publication is asserted in the bibtex and mapped to vivo information resource sub types.

UF uses bibtex output of Thomson-Reuters Web of knowledge, limited to papers that have one or more UF authors.  No Thomson-Reuters proprietary information is ever stored in VIVO.  All publication data in VIVO is public domain, non-copyright information.

UF enters all entities indexed by Thomson-Reuters.  These include traditional academic articles, as well as some proceedings papers, reviews, letters to editors, and other publications.  Thomson-Reuters does not cover all journals -- no indexing service does.  

From the data we have, we cannot determine if the publication was peer-reviewed.  We do not have impact factors for journals -- impact factors are the intellectual property of Thomson-Reuters and their reuse is not generally permitted.

## Entities

Information resource.  Each publication added to VIVO is typed as an information resource.

UF Author.  When an author is determined to be a UF author, every effort is made to associate the paper to a person at UF. The publication ingest uses name matching to attempt to locate someone at UF with the name of the author on the publication.  For most authors, this works well -- there will online one person UF with the same name as the author of the paper.  In some cases (about 5% of the time) there will multiple people at UF with the same name.  The paper ingest produces a disambiguation report indicating the possible choices.  The VIVO team manually inspects the report and assigns the paper based on previous work.

In some cases, the paper ingest must add a new UF person.  The paper ingest does not have the person's UFID, so very little information is provided.  See Attributes below.

Non-UF Author.  When an author is determined to be a Non UF-author, a person is created and the publication is associated with the person. No attempt is made to identify the person.  No attempt is made to disambiguate the person.

Corporate author.  When papers have "too many" authors (some physics papers may have thousands of authors) the paper ingest truncates the author list and puts the remaining authors in a single corporate author group named for the paper with the word "group" attached.  This corporate author is treated like all other authors.  This practice does mean that authors who appear on long author list papers, and do not appear near the front of the author list (currently set to 50 authors) will appear only in the corporate author list.  The paper will not be associated with the person's profile.

Journal.  If a paper appears in a journal previously unknown to IVO, the publication ingest will added it.  Each journal has an ISSN as a unique key.  See attributes and relationships.

Publisher.  If the publisher is previously unknown to VIVO, it is added by the publication ingest.  Publishers donor have a unique key -- they are matched their names.  There are often name variations.  The publication ingest process (see Current State) maintains an exception list which is updated with each run.

Authorship.  Each author/publication pair is represented by an authorship.  That is, if a paper has 10 authors' then10 authorship entities are created for the paper.  Each authorship indicates which person and what paper are being described.  The authorship includes the author rank on the publication (first author, second author, etc)

## Attributes

Information Resource

1. Title
1. Type
1. Date of publication
1. Publication Venue
1. DOI
1. Start page
1. End page
1. Harvest name
1. Harvest date time

UF Author

1. Name parts
1. Label containing author name.
1. UF Entity type
1. Harvest name
1. Harvest date time

Non-UF Author

1. Name Parts
1. Label containing author name
1. Harvest name
1. Harvest date time

Corporate Author

1. Label containing corporate author name, constructed from the publication title appended " Group"
1. foaf:Group type
1. Harvest name
1. Harvest date time 

Journal

1. Journal Name
1. Journal type.  
1. ISSN
1. Harvest name
1. Harvest date time

Publisher

1. Publisher Name
1. Publisher type
1. Harvest name
1. Harvest date time

Authorship

1. No label.  Authorships are not navigable in VIVO.  
1. Author rank
1. IsCorrespondingAuthor
1. Harvest name
1. Harvest date time


## Relationships

The paper is associated with each author through an intermediate authorship entity.  One authorship is created for each author-paper association.  The authorship contains the author order, as well as a property indicating whether the author is the corresponding author for the paper.

Bidirectional assertions associate the paper with its journal.

Bidirectional assertions associate the journal with its publisher.

## Current State

Paper ingest is run every week.  Bibtex is produced from Thomson-Reuters Web of Knowledge for the current week.  The bibtex is processed by a filer to insure the bibtex can be parsed and to deal with variations in the names of the publishers.  Following this improvement, a second process is produced to create create addition RDF.  This process also generates a disambiguation report.  The addition RDF is added to VIVO.  The updated filter is stored.  The new publications are sent to the vivo editors.  The disambiguation list is processed to correctly identify all UF authors.

Improvements to name matching are possible.  See the issues list for other open issues regarding ingest of publications.
# What is a UF Organization?

# What types of organizations does UF have?

UF has many type of organization.  Here are counts from March of 2013:

1. Program",54 -- amorphous at UF.  Both academic programs and informal organizations can be called programs
1. Hospital,8 -- UF&Shands hospitals and the Student Health Care Center
1. Library,18 -- campus branch libraries and the main libraries.  Everything is part of Smathers.
1. Team,1 -- amorphous, self-asserted
1. FundingOrganization,2 -- the two foundations
1. School,19 -- UF has schools such as the Fisher School of Accounting and the Dental School of Advanced Practice.  These are major chunks of colleges, formally recognized and named.  Many have departments within them.
1. Committee,17 -- mostly adhoc, some standing.
1. Museum,4 -- major free-standing museums -- Harn, etc.
1. Department,203 -- both administrative and academic roll up to here
1. Laboratory,58 -- informal
1. University,1 -- UF
1. StudentOrganization,4 -- informal for now, would be good to connect to Student Affairs who maintains a formal list
1. Foundation,5 -- free-standing, legally recognized 501C3 type organzations
1. Center,186 -- UF maintains a formal list.  The VIVO list is informal.  The VIVO list is practical -- things not formally recognized by UF but act like a center and are called a center are types as a center in VIVO.  Things that are formally centers, but have no activites are not listed as centers in VIVO.
1. CoreLaboratory,43 -- UF does not maintain a formal list.  A core laboratory is one that can and will work with an investigator who is willing to pay.  VIVO has the only list at UF.
1. Institute,38 -- UF maintains a formal list.  The VIVO list is informal.  See centers.
1. Company,4 -- UF has some wholly owned companies
1. College,16 -- UF has sixteen colleges.  When that number changes, it's always big news.
1. AcademicDepartment,142 --should always be checked against college web sites before asserting in VIVO
1. NonAcademicDepartment,44 -- positive assertion that a department is not academic.  
1. Group,18 -- could be a research group, a corporate authorship.  Not formal.
1. ExtensionUnit,72 -- IFAS extension units.  67 county units, plus special extension units.
1. AdministrativeUnit,10 -- use sparingly when a non-academic unit is not a department.  The Health Science center is an administrative unit.
1. Division,27 -- University named some of its major administrative departments "Divisions". These are actually non-academic departments "Division of Sponsored Research" is a non-academic department, despite its label.  Divisions occur in large academic departments "Division of Hepatology" in Medicine, for example.

# How to Enter a UF Organization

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
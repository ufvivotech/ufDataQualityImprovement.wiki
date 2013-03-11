# What is a UF Organization?

# What types of organizations does UF have?

UF has many type of organization.  Here is a count from March of 2013:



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
Counts of entities in VIVO are updated each month on the CTSI web site.  You can find the entity counts on the CTSI web site page [VIVO Data Staus](http://www.ctsi.ufl.edu/research/additional-services/vivo/vivo-data-status/).

## Procedure for Updating Counts

1. On the first working day of the month (or as close as possible thereafter), log on to VIVO and run the query at [Entity Count Query](http://mconlon17.github.io/sparql/count_entities.txt) in VIVO to create new counts.  A sample output is shown below.

1.  Logon to the [CTSI WordPress site](https://www.ctsi.ufl.edu/wp-login.php) and edit the HTML for the entity count table found on the page http://www.ctsi.ufl.edu/research/additional-services/vivo/vivo-data-status/

1. Check the page to see that it looks right.  Repair as needed.

## Sample output

The sample output below has been slightly edited to reduce the column width for display on this page.

     ---------------------------------------------------------------------------
     | orgs  | uf_orgs | people | uf_pe | pubs   | grants | courses | sections |
     ===========================================================================
     | 12982 | 922     | 178620 | 55921 | 55524  | 22492  | 8051    | 87268    |
     ---------------------------------------------------------------------------
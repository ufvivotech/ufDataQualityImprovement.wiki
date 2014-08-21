**This is a temporary process required until the new person ingest is in place**

Each month, we run a validation process on the home departments to insure people are in the right home departments.

## Process

1. Get a current copy of the contact data.  It has the most recent home departments.
1. Run update_homedept from the person ingest repository.
1. Add the add RDF.  Subtract the sub RDF.
1. Remove assertions having to do with restricted departments.

## Notes

1. The process does not respect restricted departments.  CONSTRUCTS should be run to remove assertions related to these departments.
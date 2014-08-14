VIVO produces logs each day that contain all actions taken in the triple store.

## Process

1. Run log_reports.py from the command line each day using

    python log_reports.py 7 300 > report.txt

where the two parameters are:

    * Days of logs to include.  7 provides a week.  Running with 7 every day provides a rolling 7 day view of activity.  During any seven day period, you should see a paper ingest, a grants ingest and a person ingest.
    * Number of items to include in subject, predicate, object frequency tables.
1. Inspect the report:
    * Do you see all the ingests?  They appear correct? Volumes appear correct?  Report problems to those running the ingests.
    * Make note of non-core users.  Is the number growing?  What are they editing?  Is it being done properly?  If not, there may be an opportunity to improve the data and train the user.
    * Make note of subjects, predicates, objects involved in changes.  As expected?  If not, consider further inspection using SPARQL queries and/or em,ail posts to the lists and/or discussion at VIVO team meeting. 

## Notes

1. All adds and subs are recorded along with the triple the was affected, and the person that made the change.  All UF automated processes have a manual step -- RDF produced by the automation is added manually through the web interface.  As a result, the process frequency table shows all changes as MANUAL.
1. log_reports.py can be found in [its GitHub repository](https://github.com/mconlon17/vivo-log-reports)
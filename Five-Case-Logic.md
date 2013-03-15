# Five Case Logic

## Background

VIVO is often updated from source data.  VIVO may or may not have a value for an attribute.  The source data may or may not have a value.  And they may both may have values that may or may not agree.  Five case logic describes what should be done by ingest processes in the business case where 1) **the source is authoritative** and 2) **the attribute can only have one value**  In the case where the source is authoritative, the value in VIVO should not be editable.  Edits made in VIVO will be overwritten by source data using five case logic.  See below.  

## The five cases

1.	VIVO has no value, the source has a value.  In this case, the source value is added to VIVO.
2.	VIVO has a value, the source has value, the values are the same.  In this case, nothing needs to be done.  VIVO already has the source value.
3.	VIVO has a value the source has no value.  In this case, the value in VIVO is removed.  VIVO can not assert something in addition to the source.  The source is authoritative.  If the source has no value, VIVO must have no value.
4.	VIVO has a value, the source has a value and the values are different.  In this case, the value in VIVO is removed and replaced with the value found in the source.
5.	VIVO has no value, the source has no value.  There is nothing to do.  Source and VIVO agree.

## Example of Five Case Logic

We can apply five case logic to the problem of maintaining primaryPhone numbers in VIVO.  We can get a list of phone numbers in VIVO.  We can get a list of phone numbers from an authoritative source (The UF directory).  We apply five case logic to compare phone numbers.  For each person, we compare their primaryPhone in VIVO to the primary phone in the source.  The five cases tell us what to do.

Five case logic should be used to maintain any attribute that meets the two criteria: 1) attribute has just one value and 2) the source is authoritative.


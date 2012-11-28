TODO: This page is a draft and shall be expanded.

Troubleshooting
---------------

### Catching data errors with traps

You can use [Cascading Traps](http://docs.cascading.org/cascading/2.0/userguide/htmlsingle/#N21366) with Cascalog to capture tuples whose processing fails. To store those tuples into a sink tap (for example a local file or hfs-textline), use the `:trap` keyword with an error sink:

````
(def errors (lfs-textline "file:///tmp/people.bad_records" :sinkmode :replace)) 
;; or (stdout) or (hfs-textline "hdfs:///tmp/...") if running on Hadoop

(<- [?name ?age]
      (people ?name ?age)
      (:trap errors)
      (< ?age 40))
````

Testing
-------

Live coding
-----------


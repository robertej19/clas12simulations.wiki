This is a log / workspace for working through how job submission works. Currently on v0.3 (as of 4/3/19)

## v0.1
-	parse scard to create instance of scard class
-	use created scard object to write runscripts
-	submit runscripts to run job

## v0.2
-	parse scard to create instance of scard class
-	use created scard object to write values into sqlite database table

###    Job submission:
-	when time to submit a job, parse scard table values to write runscripts
-	submit runscripts to run job

## v0.3
-	parse scard to create instance of scard class [this verifies scard is of right form]
-	use created scard object to wget gcard, other supplementary files from online repos
-	run verification checks of some kind to ensure wget was successful and that supplmentary files are of the right form
-	write supplementary files as varchar fields to sqlite database
-	write scard file as varchar field to sqlite database

### Job Submission:
-	when time to submit a job, query avaliable pools to determine where job should be submitted to 
-	based off what pool the job will be submitted to, use parse scard varchar field entry into appropriate runscripts
-	write the runscripts as varchar fields to sqlite database for record-keeping
-	submit runscripts to run job



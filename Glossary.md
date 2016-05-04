A glossary of terms useful for understanding Squall, its framework, and its dependencies. 

### Terms

#### Algorithm
An organizational entity used to provide a ... a particular analysis. While there may be  <br />

#### Batch
A Batch is group of jobs submitted to [HTCondor](https://research.cs.wisc.edu/htcondor/) of [Jobs](#job) <br />

#### DAG - A directed acyclic graph (DAG) is used used to represent the progression of Jobs within a [Workflow](#workflow). A DAG file refers to a structured file used to submit a Batch of Jobs to HTCondor's Directed Acyclic Graph Manager (DAGMan) meta-scheduler. More information about DAGman and DAGs can be found in HTCondor's official [documentation](http://research.cs.wisc.edu/htcondor/manual/v7.8/2_10DAGMan_Applications.html).

#### Data Collections
- contains multiple data sets <br />

#### Data Set
- pre-processed patient data to be analyzed <br />

#### Data Wrangling
- mapping data from raw form into another format <br />

#### Flask
- Python web application framework <sup>1</sup> <br />

#### HTCondor
- workload management system for computationally intensive jobs, includes job queueing mechanism, scheduling policy, priority scheme, resource monitoring, and resource management <sup>2</sup>  <br />

#### Implementation
 - the code necessary to run the specified algorithm <br />

#### Job
A single independent operation on HTCondor <br />

#### MongoDB
 - open-source, noSQL, document database <sup>4</sup><br />

#### Parameters
 - Variable input to an implementation that effects the way it is performed. Often times, a Batch consists of an array of jobs which search over all possible permutations of parameters. Parameters are shipped to the execute nodes in a file names `params.json` which your code must look for and load upon running.

### Pre & Post Scripts


#### SQLite
A self-contained, serverless, zero-configuration, transactional SQL database engine <sup>5</sup> used to manage data for the web application. [Official Website](https://www.sqlite.org/) <br />


#### Submit File
 - describes the jobs to run, input files, output files and specific requirements (like memory) for jobs <sup>3</sup> <br />


#### Workflow
A progression of jobs...

#### Wrapper Script

### References
[1] Flask, 'Flask', 2014. [Online]. Available: http://flask.pocoo.org/. [Accessed: 23- Feb- 2016]. <br />

[2] HTCondor, 'What is HTCondor?', 2016. [Online]. Available: http://research.cs.wisc.edu/htcondor/description.html. [Accessed: 23- Feb- 2016]. <br />

[3] Center for High Throughput Computing, 'About Our Approach'. [Online]. Available:  http://chtc.cs.wisc.edu/approach.shtml. [Accessed: 23- Feb- 2016]. <br />

[4] MongoDB, Inc, 'The MongoDB 3.2 Manual', 2016. [Online]. Available: https://docs.mongodb.org/manual/?_ga=1.110404421.1160983883.1456255116. [Accessed: 23- Feb- 2016]. <br />

[5] SQLite, 'About SQLite'. [Online]. Available: https://www.sqlite.org/about.html. [Accessed: 23- Feb- 2016]. <br />
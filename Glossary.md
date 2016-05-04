A glossary of terms useful for understanding [Squall](https://github.com/ikinsella/squall/wiki) and [HTCondor](#htcondor). 

### Terms

#### Algorithm
An organizational entity used to group together separate implementation of code which carries out the same task (ie. code written in different languages to perform the same task or code using different optimization routines to minimize the same objective function).<br />

#### Batch
A Batch is group of [Jobs](#job) submitted to [HTCondor](#htcondor) to perform a parameter sweep as detailed in the use case section.<br />

#### CHTC
The [Center For High Throughput Computing](http://chtc.cs.wisc.edu/) are UW-Madison's research computing facilitators. The organization provides a variety of large-scale computing resources and services for UW-affiliated researchers and their collaborators, including classically-defined high-throughput computing (HTC) and high-performance computing (HPC) resources<sup>6</sup>.

#### DAG
A directed acyclic graph (DAG) is used used to represent the progression of Jobs within a [Workflow](#workflow). A DAG file refers to a structured file used to submit a Batch of Jobs to HTCondor's Directed Acyclic Graph Manager (DAGMan) meta-scheduler. More information about DAGman and DAGs can be found in HTCondor's official [documentation](http://research.cs.wisc.edu/htcondor/manual/v7.8/2_10DAGMan_Applications.html).

#### Data Collections
An organizational entity that groups together multiple [Data Sets](#data-set) from a common source (ie. multiple subjects worth of data from the same study or the results of different pre-processing pipelines on a single subject's data). <br />

#### Data Set
A data set consists of a file or set of files that contain the data which must be transported to the [Execute Nodes](#execute-node) on HTCondor(#htcondor) for analysis.<br />

#### Execute Node
A machine in an [HTCondor](#htcondor) resource pool where computation is actually performed. Interaction with the execute node is handled entirely by the job scheduler and note the user (with the exception of [interactive jobs](#interactive-job)).

#### Flask
[Flask](http://flask.pocoo.org/) is a Python web application framework <sup>1</sup> <br />. 

#### HTCondor
[Link](https://research.cs.wisc.edu/htcondor/description.html) A High Throughput Computing software system used by the  for computationally intensive jobs, includes job queueing mechanism, scheduling policy, priority scheme, resource monitoring, and resource management <sup>2</sup>  <br />

#### Implementation
An implementation consists of compiled code or a distribution of an interpreter and source code which must be shipped to the [Execute Node](#execute-node) to run an analysis <br />

#### Interactive Job
An interactive session which transports the user to a build machine in the [CHTC's](#chtc) resource pool. These sessions are useful for [compiling and testing code](http://chtc.cs.wisc.edu/inter-submit.shtml) prior to submission as part of a batch.

#### Job
A single unit of computation deployed within an [HTCondor](#htcondor) resource pool. Using [Squall](https://github.com/ikinsella/squall/wiki), Jobs are deployed as parts of a larger [Workflow](#workflow) known as a [Batch](#batch). For an introduction to running simple jobs on HTCondor, we recommend following this [tutorial](http://chtc.cs.wisc.edu/helloworld.shtml). <br />

#### MongoDB
An open-source, noSQL, document database <sup>4</sup>. [Squall](https://github.com/ikinsella/squall/wiki) uses MongoDB to store the results and meta-data from completed [Batches](#batch) so that they are readily accessible for further analysis and exploration.<br />

#### Parameters
Variable inputs to an [Implementation](#implementation) which define the way that effects the way it is performed. Often times, a Batch consists of an array of jobs which search over all possible permutations of parameters. Parameters are shipped to the execute nodes in a file names `params.json` which your code must look for and load upon running.

#### Pre & Post Scripts
Scripts executed on the [Submit Node](#submit-node) as part of a [DAG](#dag). [Squall](https://github.com/ikinsella/squall/wiki) uses these scripts to rearrange and conglomerate the results files returned by the individual [Jobs](#job) of a [Batch](#batch).

#### SQLite
A self-contained, serverless, zero-configuration, transactional SQL database engine <sup>5</sup> used to manage data for the web application<sup>5</sup>. [Official Website](https://www.sqlite.org/) <br />


#### Submit File
 A submit file is the input to [HTCondor](#htcondor) needed to run a single [Job](#job). The file contains information about the input files, output files, executables, and specific requirements (like memory) needed to run the job on the [Execute Node](#execute-node)<sup>3</sup>. Please refer to the official [documentation](https://research.cs.wisc.edu/htcondor/manual/v8.2/2_5Submitting_Job.html) for submit file syntax and formatting. <br />

#### Submit Node
A server connected to an HTCondor(#htcondor) resource pool which is used to deploy batches computation. For details about gaining access to a [CHTC](#chtc) submit node or obtaining you own, please refer to the [CHTC's instructions](http://chtc.cs.wisc.edu/get-submit-node.shtml).

#### Workflow
A well-defined progression of jobs or tasks in which a final process is completed. Squall supports workflows consisting of large parameter sweeps as detailed in the [Use Case](https://github.com/ikinsella/squall/wiki#use-case) section.

#### Wrapper Script
An executable which is generated by [Squall](https://github.com/ikinsella/squall/wiki) and executed by [HTCondor](#htcondor) on the [Execute Node](#execute-node). The wrapper script is responsible for: downloading all data files for the [Data Set](#data-set), downloading/uncompressing all source code [archive files](https://en.wikipedia.org/wiki/Tar_(computing)) for the [Implementation](#implementation), executing all [Setup Scripts] for the [Implementation](#implementation), running the [Implementation's](#implementation) executables, and cleaning up the [Execute Node](#execute-node) upon Abortion/Completion of the [Job](#job).

### References
[1] Flask, 'Flask', 2014. [Online]. Available: http://flask.pocoo.org/. [Accessed: 23- Feb- 2016]. <br />

[2] HTCondor, 'What is HTCondor?', 2016. [Online]. Available: http://research.cs.wisc.edu/htcondor/description.html. [Accessed: 23- Feb- 2016]. <br />

[3] Center for High Throughput Computing, 'About Our Approach'. [Online]. Available:  http://chtc.cs.wisc.edu/approach.shtml. [Accessed: 23- Feb- 2016]. <br />

[4] MongoDB, Inc, 'The MongoDB 3.2 Manual', 2016. [Online]. Available: https://docs.mongodb.org/manual/?_ga=1.110404421.1160983883.1456255116. [Accessed: 23- Feb- 2016]. <br />

[5] SQLite, 'About SQLite'. [Online]. Available: https://www.sqlite.org/about.html. [Accessed: 23- Feb- 2016]. <br />

[6] Center for High Throughput Computing, 'CHTC Home'. [Online]. Available:  http://chtc.cs.wisc.edu/. [Accessed: 5- May- 2016]. <br />
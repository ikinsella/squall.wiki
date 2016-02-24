![](https://www.amrita.edu/sites/default/files/computational_1.jpg)

Welcome to the Squall wiki! 

This wiki includes information on the following areas:
* [What is Squall?](#what-is-squall)
* [Motivation](https://github.com/ikinsella/squall/wiki/Motivation)
* [Usage Instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions)
* [Features](https://github.com/ikinsella/squall/wiki/Features)
* [Developer Documentation](https://github.com/ikinsella/squall/wiki/Development-Documentation)
* [Future Development](https://github.com/ikinsella/squall/wiki/Future-Development)
* [Glossary](https://github.com/ikinsella/squall/wiki/Future-Development)
* [FAQ](https://github.com/ikinsella/squall/wiki/FAQ)

# What is Squall? 

Squall is a web application whose primary purpose is to facilitate use of the [HTCondor](http://chtc.cs.wisc.edu/) job scheduler for workflows consisting of large parameter sweeps by easing the deployment of large batches of jobs and aggregating the output of these jobs in a database for analysis. The development of Squall was inspired by challenges faced by multi-variate pattern analysis research at the University of Wisconsin-Madison, but it can be applied by researchers in any domain employing similarly structured computational workflows (Biomedical Informatics, Optimization, ect.). 

The web application consists of a number of forms used to collect the information (code, data, parameters, etc.) required to deploy computation on [HTCondor](http://chtc.cs.wisc.edu/) execute nodes and metadata to organize the results of this computation. Squall uses this information to generate all of the dags, submission files, wrapper scripts, and pre/post scripts required deploy a batch of jobs using [HTCondor](http://chtc.cs.wisc.edu/). The results of a a single batch of jobs are aggregated into a single [JSON](https://en.wikipedia.org/wiki/JSON) file which can be returned to Squall for organization and storage in a common location. Results and meta-data are organized in [MongoDB](https://www.mongodb.org/) (a document based database) to facilitate access for analysis by querying on any attribute or item of metadata. 

In short, Squall is an:
 * Efficiency tool to automate the deployment parameter sweeps on [HTCondor](http://chtc.cs.wisc.edu/) 
 * Organizational tool to track provenance of results generated from these sweeps
 * Analysis tool to facilitate the access and results across many parameter sweeps

![](https://github.com/ikinsella/squall/blob/master/images/Workflow.png)

The above image depicts a typical workflow using Squall to deploy jobs and collect the results. First a user would use the Squall web application to submit information (code, data, etc.) for the jobs they would like to deploy. This information will be used to generate a .zip file containing a directory structure with all of the dags, submission files, wrapper scripts, and pre/post scripts to deploy the batch of jobs. The user must transports this zip file to the submit node (using scp, filezilla, ect.), unzips the directory structure, and launches the top level dag (sweep.dag) to . Once the jobs are completed, the user returns to the web application to submit their results JSON file. For a more detailed explanation on how to use Squall, please see our [usage instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions) page. 

For more information on HTCondor, please see the [Center for High Throughput Computing](http://chtc.cs.wisc.edu/) website.
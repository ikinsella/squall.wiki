![](https://www.amrita.edu/sites/default/files/computational_1.jpg)

Welcome to the Squall wiki! 

Topics:
* [Motivation](#motivation)
* [What is Squall?](#what-is-squall)
* [Use Case](#use-case)
* [A Typical Workflow](#a-typical-workflow)
* [Usage Instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions)
* [Developer Documentation](https://github.com/ikinsella/squall/wiki/Development-Documentation)
* [Future Development](https://github.com/ikinsella/squall/wiki/Future-Development)
* [Glossary](https://github.com/ikinsella/squall/wiki/Glossary)
* [FAQ](https://github.com/ikinsella/squall/wiki/FAQ)

# Motivation

Functional Magnetic Resonance Imaging (fMRI) provides a means to record neural activity in human subjects, providing a means for basic and medical science researchers to investigate new and exciting avenues. However, the complexity of this data poses many challenges to meaningful interpretation, thereby motivating the development of novel analysis techniques that leverage statistical machine learning methods. Unfortunately, there exists a high degree of variability in how these types of analyses are conducted across the neuroimaging literature, and the interpretation of fMRI data can vary significantly depending on which analysis methods are used. With a vast array of machine learning tools to choose from and few direct comparisons between them, there does not exist a consensus on how or when to use a particular method. Consequently, these factors make it difficult to compare results across different studies, assess competing models of neural activity, and reproduce previous findings. 

Our clients, seek to address these problems by carrying out large scale studies, but the amount of computational power needed to do so makes single-workstation and single-cluster workflows infeasible. To overcome these limitations, the UW-Madison Center for High-Throughput Computing (CHTC) has provided access to large pools of distributed computing resources, but the process of maintaining workflows on these resources is often cumbersome and restrictively time consuming. As a result, the bottleneck in the research pipeline had shifted from the availability of computing resources to the user’s ability to conduct computational workflows.

# What is Squall? 

In response to the aforementioned obstacles, we have designed an application, Squall, to facilitate the use of distributed computing resources for fMRI analysis. The system consists of a ‘front-end’ web application to gather user input, ‘back-end’ web server to automate the process of deploying workflows, and a database to organize and facilitate examination of the results returned by completed analyses. As a whole, Squall alleviates the previously mentioned bottlenecks by providing a means to manage more scalable workflows on distributed computing resources.

The web application consists of a number of forms used to collect the information needed to run computation on [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor) [execute nodes](https://github.com/ikinsella/squall/wiki/Glossary#execute-nodes) such as URLs to [code](https://github.com/ikinsella/squall/wiki/Glossary#implementation) and [data](https://github.com/ikinsella/squall/wiki/Glossary#data-set), executables, and system requirements (memory, disk, space, ect.). Additionally, the application collects metadata used to organize the results returned by these computations. Squall uses this information to generate a file structures consisting of [DAGs](https://github.com/ikinsella/squall/wiki/Glossary#dag), [Submit Files](https://github.com/ikinsella/squall/wiki/Glossary#submit-file), [Wrapper Scripts](https://github.com/ikinsella/squall/wiki/Glossary#wrapper-script), and [Pre/Post Scripts](https://github.com/ikinsella/squall/wiki/Glossary#pre-&-post-scripts) that are used to deploy [Parameter Sweeps](https://github.com/ikinsella/squall/wiki/Glossary#workflow) using [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor). The results from completed [Parameter Sweeps](https://github.com/ikinsella/squall/wiki/Glossary#workflow) are returned to the web application for organization and storage. These results (and the meta-data associated with them) are collected in [MongoDB](https://github.com/ikinsella/squall/wiki/Glossary#mongodb) (a document based database) where they are easily accesible to the user for exploration, analysis, and visualization via any number of extensions.

# Use Case

While Squall was inspired by challenges faced in fMRI analysis, there is nothing domain specific about it. More generally, Squall is a web application which can be used facilitate use of the [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor) job scheduler for computationally intensive [workflows](https://github.com/ikinsella/squall/wiki/Glossary#workflow) that fit the formula presented below: 

1. Sweep: This phase consists of the deployment of hundred or thousands of [Jobs](https://github.com/ikinsella/squall/wiki/Glossary#job) of the same analysis (same [Implementation](https://github.com/ikinsella/squall/wiki/Glossary#implementation) run with the same [Data Set](https://github.com/ikinsella/squall/wiki/Glossary#data-set)), each which are each fed a different permutation of [Parameters](https://github.com/ikinsella/squall/wiki/Glossary#parameter). This style of mass deployment allows the researcher to explore vast spaces of tuning [Parameters](https://github.com/ikinsella/squall/wiki/Glossary#parameter) in order to find an optimal set, perform repeated simulations with different random seeds, or even perform model validation procedures such as [Cross Validation](https://en.wikipedia.org/wiki/Cross-validation_(statistics)) or [Permutation Testing](https://en.wikipedia.org/wiki/Resampling_(statistics)).

2. Summarize: In this phase, the researcher must aggregate and explore the results of the [Parameter](https://github.com/ikinsella/squall/wiki/Glossary#parameter) Sweep performed in step 1 to determine what the next steps are (ie. run more simulations, explore a different [Parameter](https://github.com/ikinsella/squall/wiki/Glossary#parameter) spaces, fit a final model with the set of [Parameters](https://github.com/ikinsella/squall/wiki/Glossary#) chosen via Cross Validation, or calculate summary statistics of the results to determine an effect size).

3. Final Fit: The information gained in step 2 is acted upon which may require additional computation or analysis.

![](https://github.com/ikinsella/squall/blob/master/images/WorkflowDiagram.png)

consisting of [parameter sweeps](https://github.com/ikinsella/squall/wiki/Glossary#parameter) by easing the deployment of large batches of jobs and aggregating the output of these jobs in a database for analysis. The development of Squall was inspired by challenges faced by multi-variate pattern analysis research at the University of Wisconsin-Madison, but it can be applied by researchers in any domain employing similarly structured computational workflows (Biomedical Informatics, Optimization, ect.). 

For more information on the [HTCondor](https://research.cs.wisc.edu/htcondor/) job scheduler and obtaining access to [High Throughput Computing](https://en.wikipedia.org/wiki/High-throughput_computing) resources, please see the [Center for High Throughput Computing](http://chtc.cs.wisc.edu/) (CHTC) and [Open Science Grid](http://www.opensciencegrid.org/) (OSG) websites.

# A Typical Workflow

The following image depicts a typical [workflow](https://github.com/ikinsella/squall/wiki/Glossary#workflow) using Squall to deploy computation and collect results.

![](https://github.com/ikinsella/squall/blob/master/images/ColorWorkflow.png)

 1.  The user submits information to the Squall web application containing the information needed to deploy a [Batch](https://github.com/ikinsella/squall/wiki/Glossary#batch) on [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor). This information is stored in the web application's [database](https://github.com/ikinsella/squall/wiki/Glossary#sqlite) where it can be accessed in step 2.

2. Squall generates a .zip file containing a directory structure containing all of the [DAGs](https://github.com/ikinsella/squall/wiki/Glossary#dag), [Submit Files](https://github.com/ikinsella/squall/wiki/Glossary#submit-file), [Wrapper Scripts](https://github.com/ikinsella/squall/wiki/Glossary#wrapper-scripts), and [Pre/Post Scripts](https://github.com/ikinsella/squall/wiki/Glossary#pre-&-post-scripts) needed to deploy a [Batch](https://github.com/ikinsella/squall/wiki/Glossary#batch) on [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor).

3. The user downloads and transports this .zip file to the [Submit Node](https://github.com/ikinsella/squall/wiki/Glossary#submit-node) using a [File Transfer Protocol (FTP)](https://en.wikipedia.org/wiki/File_Transfer_Protocol) ([SCP](https://en.wikipedia.org/wiki/Secure_copy), [FileZilla](https://filezilla-project.org/), ect.). 

4. On the [Submit Node](https://github.com/ikinsella/squall/wiki/Glossary#submit-node), the user unzips the directory structure and [submits](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit_dag.html) the top level [DAG](https://github.com/ikinsella/squall/wiki/Glossary#dag) (sweep.dag).

5. The [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor) job scheduler, instructed by the information contained in the file structure, deploy [Jobs](https://github.com/ikinsella/squall/wiki/Glossary#job) across available [Execute Nodes](https://github.com/ikinsella/squall/wiki/Glossary#execute-node) in the [CHTC's](https://github.com/ikinsella/squall/wiki/Glossary#chtc) resource pools.

6. When the [Jobs](https://github.com/ikinsella/squall/wiki/Glossary#job) are completed, they each return individual results files. Upon completion of the entire [Batch](https://github.com/ikinsella/squall/wiki/Glossary#batch), these results files are aggregated into a single [JSON](https://en.wikipedia.org/wiki/JSON) structure by the [Post Script](https://github.com/ikinsella/squall/wiki/Glossary#pre-&-post-scripts). 

7. Finally, the user returns to the [Submit Node](https://github.com/ikinsella/squall/wiki/Glossary#submit-node) to collect this file (Batch
Name.json) and submit it to the web application where it is stored in a [Database](https://github.com/ikinsella/squall/wiki/Glossary#mongodb) for later analysis.

**For a more detailed explanation of this process, please see our [usage instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions) page.** 

![](https://www.amrita.edu/sites/default/files/computational_1.jpg)

Welcome to the Squall wiki! 

This wiki includes information on the following areas:
* [What is Squall?](#what-is-squall)
* [Motivation](https://github.com/ikinsella/squall/wiki/Motivation)
* [Features of Squall](https://github.com/ikinsella/squall/wiki/Features)
* [Usage Instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions)
* [Developer Documentation](https://github.com/ikinsella/squall/wiki/Development-Documentation)

# What is Squall? 

Squall is a web application for performing multi-voxel pattern analysis with [HTCondor](http://chtc.cs.wisc.edu/). The web application contains numerous forms to submit the necessary components for your jobs, as well as additional meta-data. This additional meta-data is stored in a database, that can be searched should you wish to re-run analyses. Once all the necessary information is in the database, you can use Squall to generate the HTCondor submission files. 

Once your jobs on HTCondor are completed and your results are in a JSON format, those can be submitted to the database. After your results JSON is in the database, you will be able to query write queries for your data. 

![](https://github.com/ikinsella/squall/blob/master/images/Workflow.png)

The above image depicts a typical workflow for multi-voxel pattern analysis utilizing Squall.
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

Squall is a web application for performing multi-voxel pattern analysis with [HTCondor](http://chtc.cs.wisc.edu/). The web application contains numerous forms to submit the necessary components for your jobs, as well as additional meta-data. This additional meta-data is stored in a database, that can be searched should you wish to re-run analyses. Once all the necessary information is in the database, you can use Squall to generate the HTCondor submission files. It can also be used to store and organize the results of your analyses. In other words, the results files returned from HTCondor can be submitted to Squall and stored in Squall's database. Doing this will allow you to later query your jobs for specific values, parameters, etc. 

![](https://github.com/ikinsella/squall/blob/master/images/Workflow.png)

The above image depicts a typical workflow for multi-voxel pattern analysis utilizing Squall. First a user would come to the Squall web application with their necessary information (code, data, etc.). This information could then be submitted to Squall and used to create a .zip file containing the HTCondor submission files. The user must then go to their submit node, unzip the files and launch their jobs. Once the jobs are completed, the user returns to the web application to submit their results JSON file. For a more detailed explanation on how to use Squall, please see our [usage instructions](https://github.com/ikinsella/squall/wiki/Usage-Instructions) page. 

For more information on HTCondor, please see the [Center for High Throughput Computing](http://chtc.cs.wisc.edu/) website.
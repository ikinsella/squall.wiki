<h1>Introduction</h1>
This is an introductory tutorial to get you started with using Squall.  It assumes you have already set up Squall correctly and are able to load the web application. See the [Usage Instructions](https://github.com/ikinsella/squall/wiki/Usage_Instructions) page if you are having trouble with this.

<h3>Make your user account</h3>
First login with your lab login information (should be provided to you by your PI).  Once logged in, navigate to the create user page and add your user information.  Make sure your launch directory points to where you will be submitting jobs from. 

![](https://github.com/ikinsella/squall/blob/master/images/CreateUser.png)

<h1>Fibonocci sequence tutorial</h1>
<h4>Algorithms Page</h4>
Navigate to the algorithms tab.  Click Add New Algorithm.  Add a name, description, and tags (optional). Click submit.

![](https://github.com/ikinsella/squall/blob/master/images/Algorithms.png)

Now add a new implementation. Add a name and description as above.  Also add the above algorithm.  In the URL Forms field add the URL of the tar file which contains both the implementatin and setup script.  In this example the URL Field is **http://proxy.chtc.wisc.edu/SQUID/zjpetersen/MatFib.tar.gz** where MatFib.tar.gz contains both setup.sh (the setup script) and implementation (the matlab implementation of the fibonacci algorithm).  MORE INFO ON HOW TO CREATE THE MATLAB IMPLEMENTATION AND SETUP SCRIPT. 

The setup scripts field is the location of the setup script after the tar file in untarred. For example, here it would be **bin/setup.sh**. Similarly, the executable would be **bin/executable**.  

<h4>Data Page</h4>

<h4>Experiments Page</h4>
Navigate to the experiments page and add a new experiment.

![](https://github.com/ikinsella/squall/blob/master/images/Experiments.png)

<h4>Uploading results to Squall database</h4>



<h3>Copying files to the SQUID proxy and submit node</h3>
The needed files are stored in the Examples folder.  They must be copied to the SQUID proxy server before the dag file is ran.  However, first you must tar the files.  For example, if your shell script and executable live in the bin/ folder, then tar them by using the command tar -cvzf MatFib.tar.gz  Next, copy To do this, on your local machine type scp pathtosquall/Examples/xxx.  Talk about how to tar files and where you get your executable file from
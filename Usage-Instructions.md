This page provides instructions on how to use Squall to create HTCondor batches, and how to setup Squall on your machine. 

* [Running Squall Locally](#running-squall-locally)
* [Logging in and Creating a User](#logging-in-and-creating-a-user)
* [Using Squall to Create Condor Submission Files](using-squall-to-create-condor-submission-files)
 * [Algorithm](#algorithm-)
 * [Data](#data-)
 * [Experiment](#experiment-)
 * [Batch](#batch)
 * [Tags](#tags)
* [Submitting Results to Squall](#submitting-results-to-squall)

# Running Squall Locally*
1. From the command line clone the repository 
<br />`git clone https://github.com/ikinsella/squall.git`
2. Change directory to flaskapp
<br />`cd squall/flaskapp/`
3. Make the python virtual environment 
<br />`make env`
4. Activate the virtual environment 
<br />`source env/bin/activate`
5. Create database and server
<br />`python manage.py createdb` (first time only)
<br />`python manage.py runserver`
6. Open Chrome and navigate to localhost (http://127.0.0.1:5000/)
<br /><br />* You must use a Unix based OS

# Logging in and Creating a User
1. Log in with the username 'admin' and the password 'password'
 * Note: The default admin username and password can be changed by editing line 73 of manage.py
2. Create a new user by navigating to the Create User tab<br />
 * The HTCondor Submit directory field should contain the absolute path to the HTCondor submit node directory that you will be launching jobs from.
 * This must be the **full** path<br />
 * For example, the path would be '/home/your-username' if the account on the submit node is named you-username and you intend to launch jobs from your home directory
3. Logout of admin, and log in as the newly created user

# Using Squall to Create Condor Submission Files<br />
Note: All names given to objects using Squall must be unique otherwise they will not be accepted

## Code (Pre-Processing, Analysis, ect.) <br />
### Algorithm
An Algorithm is an entity describing the computation you intend to be run within a single job. This could be a simulation, pre-processing procedure, or analysis. While an algorithm may be implemented in many ways (differences in programming language, different optimization routines for a common cost function, ect.), these implementation-level differences do not entail different algorithms for sake of organizing ones research using squall. An example of an algorithm could be the LASSO, there are multiple ways to implement this algorithm, each implementation is solving the same problem (down to differences in tuning parameters).

1. Give the Algorithm a name, description (optional), and tags (optional)
 * This entity purely organizational and will help keep track of the computations run and results collected
2. Submit your algorithm

### Implementation 
As described in the Algorithm section, an Implementation is the entity which embodies the code (specific implementation of an algorithm) that will be executed for each job.

1. Give the Implementation a name and select the parent algorithm to which it will be linked
2. Provide a URL to downloadable source code tarball
 * For UW-Madison CHTC users, we recommend hosting your code on the SQUID proxy. Instructions for putting files on SQUID can be found [here](http://chtc.cs.wisc.edu/file-avail-squid.shtml)
 * This URL must point to a [tar.gz](http://www.simplehelp.net/2008/12/15/how-to-create-and-extract-zip-tar-targz-and-tarbz2-files-in-linux/) file, which will be un-tarred behind the scenes by Squall's wrapper scripts
3. Provide the path to a setup shell script (optional), which will be sourced to modify the environment prior to execution of the executable
 * The path provided must point to the location of the setup script within your source code directory
 * i.e. if your un-tarred source code directory was named MyCode and the setup script contained in the top level was named setup.sh the provided path would be 'MyCode/setup.sh'
be run before the executable and used to setup the runtime environment
 * Can be used to move files around from the untarred source 
 * Can be used to setup environment variables
 * i.e. a setup script may be used to setup the environment variables needed to run compiled matlab code with the runtime environment
4. Add a path to the executable file that will be used 
 * If you are using MATLAB, an example of the executable would be the compiled MATLAB code. Note that code must be compiled before submitting it to Squall.
 * This should be the path to the executable relative to the level above the source code directory (see setup.sh example)
5. Provide a name and description (optional) along with any tags (optional) you'd like
6. Submit Implementation 

## Data <br />
### Data Collection
A data collection contains multiple data sets. 

1. Give the data collection a name, description (optional), and tags (optional)
 * This is for your own organization
2. Submit data collection 

### Data Sets
Data sets are pre-processed patient data to be analyzed. <br />

1. Give the Data Set a unique name and select the associated data collection
2. Provide URL(s) to data files on the SQUID proxy 
 * See HTC's instructions for putting files on [SQUID](http://chtc.cs.wisc.edu/file-avail-squid.shtml)
 * URL(s) to data sets must be to the data file, **not** a tar, zip, or directory (i.e. one URL per data set)
3. Add a description for the data set, and any associated tags you'd like
4. Submit data set

## Experiment <br />
An experiment is a group of data collections which can have multiple algorithms operating on them.

1. Give the Experiment a name
2. Add associated Data Collections and Algorithms to the Experiment
3. Add a description for the experiment and added any tags you'd like
4. Submit 

## Batch<br />
A batch is an experiment with a list of parameters which are to be used with each algorithm for each data set.  

### Create a Batch
1. Name the batch
2. Provide associated Experiment, Implementation, and Data Set
 * If you want to run multiple data sets or implementations, then additional batches will have to be created
3. Submit a parameter file
 * The parameters specified here are used on the implementation of an algorithm
 * Must be .yaml or .yml
 * See example of .yaml file [here](https://github.com/crcox/condortools)
4. Specify the minimum memory per job and the minimum disk space per job
 * If you are unsure on these numbers run a sample job and check the disk usage ([instructions here](http://chtc.cs.wisc.edu/check-quota.shtml))  to refine your estimate 
5. Check Flock if you wish to expand the pool of resources to the entire UW resource pool instead of just the CHTC pool
6. Check Glide to expand pool to search the whole Open Science Grid
7. Add description and tags

### Download Launch Files 
Use Squall to generate the Condor launch files, with the specified batch information. 

1. Select the batch whose launch files you want 
 * Make sure you are logged in as the user you plan on actually launching the batch on HTCondor as, this is because the files generated will use the HTCondor directory associated with the logged in user
2. Log in to HTCondor, unpack the files, and launch the jobs
 * See HTC's instructions for submitting jobs via a [DAG](http://research.cs.wisc.edu/htcondor/manual/current/2_10DAGMan_Applications.html#SECTION003104000000000000000)
 * Squall will provide the DAG in the top level of the files

## Tags
Tags are used to add meta-data to other objects. 

1. Provide the name of the tag
2. Submit 

# Submitting Results to Squall

1. Return to Squall and navigate to the Batch page
2. Under 'Upload Results' select the batch which these results correspond to
3. Upload the associated **JSON** results returned from HTCondor
4. Submit
 * These results are now in the database and can be queried


In this scenario, one of your URLs would be to runtime environment for this code. 
 * HTC's instructions for [MATLAB jobs](http://chtc.cs.wisc.edu/matlab-jobs.shtml)
 * HTC's instructions for [R jobs](http://chtc.cs.wisc.edu/MATLABandR.shtml) 
 * HTC's instructions for [Python jobs](http://chtc.cs.wisc.edu/python-jobs.shtml) 
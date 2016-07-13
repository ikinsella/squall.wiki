This page provides instructions on how to use Squall to create HTCondor batches, and how to setup Squall on your machine. 

* [Running Squall Locally](#running-squall-locally)
* [Logging in and Creating a User](#logging-in-and-creating-a-user)
* [Using Squall to Create Condor Submission Files](using-squall-to-create-condor-submission-files)
 * [Algorithm](#algorithm)
 * [Data](#data-)
 * [Experiments](#experiments)
 * [Tags](#tags)
* [Submitting Results to Squall](#submitting-results-to-squall)
* [Querying Results](#querying-results)
* [Specifying Parameters for a Batch](#specifying-parameters-for-a-batch)
* [Writing Analyses For Squall & Condor](#writing-analyses-for-squall-and-condor)

# Running Squall Locally

**Prerequisites:**
* [Unix](http://www.ee.surrey.ac.uk/Teaching/Unix/unixintro.html) based operating system
* [Python](https://www.python.org/downloads/)
* MongoDB (instructions to install can be found [here](https://docs.mongodb.org/manual/installation/))

1. From the command line clone the repository 
<br />`git clone https://github.com/ikinsella/squall.git`
2. Change directory to flaskapp
<br />`cd squall/flaskapp/`
3. Make the python virtual environment (First time only)
<br />a. If you do not have pip & virtualenv installed:
<br />`make env`
<br />b. If you already have pip & virtualenv installed:
<br />`virtualenv env`
<br />`source env/bin/activate`
<br />`make deps`
4. Activate the virtual environment (Skip if you followed step 3)
<br />`source env/bin/activate`
5. Open a new terminal and run the mongo server
<br />`mongod`
6. Open a new terminal and run the flask server
<br />`python manage.py createdb` (first time only)
<br />`python manage.py runserver`
7. Open Chrome and navigate to localhost (http://127.0.0.1:5000/)

# Logging in and Creating a User
1. Log in with the username 'admin' and the password 'password'
 * Note: The default admin username and password can be changed by editing line 73 of manage.py
2. Create a new user by navigating to the 'Users' tab and selecting the 'Create New User' option<br />
 * The HTCondor Submit directory field should contain the absolute path to the HTCondor submit node directory that you will be launching jobs from.
 * This must be the **full** path<br />
 * ie. the path would be '/home/your-username' if the account on the submit node is named you-username and you intend to launch jobs from your home directory
3. Change the password and launch directory for the admin account.
4. Logout of admin, and log in as the newly created user

# Using Squall to Create Condor Submission Files<br />
## Overview and philosophy of Squall
Squall unravels the tangle of code and data that goes into developing and assessing potentially novel and ground-breaking algorithms on real-world problems by imposing a structure of abstractions on the front end that map into a database on the back-end. The major organizational elements of this structure are Algorithms, Datasets, and Experiments. In turn, Algorithms may have various Implementations, and Experiments may contain many individual [Jobs](https://github.com/ikinsella/squall/wiki/Glossary#job) which are dispatched in [Batches](https://github.com/ikinsella/squall/wiki/Glossary#batch). Let's break down each of these elements in turn.

## Code (Pre-Processing, Analysis, ect.) <br />
### Algorithm
In squall, an [Algorithm](https://github.com/ikinsella/squall/wiki/Glossary#algorithm) is an organization entity used to group together sets of [Implementations](https://github.com/ikinsella/squall/wiki/Glossary#implementation). This means that an Algorithm does not point to a particular piece of code, but rather defines a bin that certain pieces of code can be placed into. One use-case of this abstraction would be an experiment intended to evaluate several implementations of a single algorithms against a series of benchmark datasets. Results could be queried by an Algorithm to receive information about all implementations at once. It's important to keep in mind, though, that an Algorithm is simply a label that relates a set of Implementations, and an Implementation can be any piece of executable code. It is completely up to the user how Implementations will be organized into Algorithms.

1. Fill out the [Algorithm] a name, description (optional), and tags (optional) fields
2. Submit your Algorithm

![](https://github.com/ikinsella/squall/blob/master/images/Algorithm-page-usage.png)

### Implementation 
An Implementation points to a piece of code and gives it a handle that can be used to reference it within squall. The piece of code being referenced will contain at least two components: a setup script which can be used to configure the environment on the machine that will execute the code (i.e., an "execute node"), and the executable itself. 

1. Fill out the Implementation name field and select the parent Algorithm to which it will be linked
2. Provide a URL to downloadable source code tarball
 * For UW-Madison CHTC users, we recommend hosting your code on the SQUID proxy. Instructions for putting files on SQUID can be found [here](http://chtc.cs.wisc.edu/file-avail-squid.shtml)
 * This URL must point to a [tar.gz](http://www.simplehelp.net/2008/12/15/how-to-create-and-extract-zip-tar-targz-and-tarbz2-files-in-linux/) file, which will be un-tarred behind the scenes by Squall's wrapper scripts
3. Provide the path to a setup shell script (optional), which will be sourced to modify the environment prior to execution of the executable
 * Can be used to move files around from the untarred source and set environment variables
 * ie. a setup script could be used to set the environment variables needed to run compiled matlab code with the runtime environment
 * The path provided must point to the location of the setup script within your source code directory
 * ie. if your un-tarred source code directory was named 'MyCode' and the setup script contained in the top level was named 'setup.sh', the provided path would be 'MyCode/setup.sh'
4. Add a path to the executable file that will run your computation
 * This should be the path to the executable relative to the level above the source code directory (see setup script example above)
 * If you are using MATLAB, an example of the executable would be the compiled MATLAB code. Note that this code must be compiled and present in your source directory prior to submitting it via Squall
 * For more information about compiling your code and designing your executable to cooperate with Squall and the execute node, see [Writing Analyses For Squall & Condor](#Writing-Analyses-For-Squall-&-Condor)
5. Fill out the description field (optional) and select any tags (optional) from the tag list you'd like
6. Submit the Implementation 

![](https://github.com/ikinsella/squall/blob/master/images/Implementation-usage.png)

## Data <br />
### Data Collection
A Data Collection is an organizational entity containing multiple data sets with a common tie. In the context of fMRI analysis, these could be a collection of scans from a single study, each from a different subject. These scans may be processed independently, but a link is necessary to track provenance. Another relevant example in the field of machine learning includes a collection of design matrices derived from a single data set using different pre-processing or feature extraction methods. Like the Algorithm entity, this is purely an organization entity used to link data with a common source.

1. Fill in the name, description (optional), and tags (optional) fields for the Data Collection
   * This is similar to what was done for the Algorithm item above
2. Submit data collection 

### Data Sets
A Data Set is an entity describing the data, contained in one or more files, on which the analysis of a single job will be performed. These files must be transported to the submit node in order to perform computation and can be of any format that your code uses. <br />

1. Fill in the name field for the Data Set and select the parent Data Collection to which it will be linked
   * Similar to what was done for the Implementation item
2. Provide URL(s) to the data files on the SQUID proxy 
 * See HTC's instructions for putting files on [SQUID](http://chtc.cs.wisc.edu/file-avail-squid.shtml)
 * URL(s) to data sets must be to the data file, **not** a tar, zip, or directory (one URL per data file)
3. Add a description for the Data Set (optional), and any associated tags (optional) you'd like
4. Submit the Data Set

## Experiments<br />
### Experiment
An experiment is another organizational afforded to researchers in order to ease the analysis of all the results belonging to a specific project. For this reason, a Experiment is an umbrella term containing any number of Data Collections, Data Sets, Algorithms, and Implementations. For instance, an Experiment may consist of a cognitive neuroscientists trying out many analysis techniques (Algorithms) on a single set of scans (Data Collection), an applied mathematician evaluating the performance of different optimization routines (Implementations) for a single problem (Algorithm) under many different circumstances (Data Collections), or even a data scientist benchmarking the results of many different analyses (Algorithms) across a corpus of Data Collections.

1. Open the new experiment form by clicking 'Add New Experiment'
2. Fill out the name field for the experiment
3. Add associated Data Collections and Algorithms to the Experiment
4. Add a description (optional) to the Experiment and add any tags (optional) you'd like
5. Submit the Experiment

### Batch
A Batch is a collection of jobs which make up a single parameter sweep. A Batch is created with a list of parameters with a list of parameters which are to be used with each algorithm for each data set.  To create a batch, click on 'create new batch' and do the following:
1. Name the batch
2. Provide associated Experiment, Implementation, and Data Set
 * If you want to run multiple data sets or implementations, then additional batches will have to be created
3. Submit a [parameter file](#Specifying-Parameters-for-a-Batch)
 * File must have the extensions: `.yaml` or `.yml`
4. Specify the minimum required memory and disk space needed to successfully complete each job
 * To obtain good approximations of these requirements, run a sample job and check the disk usage ([instructions here](http://chtc.cs.wisc.edu/check-quota.shtml))  to refine your estimate 
5. Check Flock if you wish to expand the pool of available resources beyond the CHTC pool to other HTCondor pools within the UW Grid
 * Good for jobs that run ~8 hours or less
6. Check Glide to expand pool of available resources to the entire Open Science Grid
 * Good for jobs that run ~4 hours or less
 * Note: If you intend on using a shared file system to deliver data rather than the SQUID proxy (for privacy reasons), you should **NOT** Flock or Glide your Batch
7. Add a description (optional) to the Batch and add any Tags (optional) you'd like
8. Submit the Batch

### Download Launch Files 
Use Squall to generate the Condor launch files, with the specified Batch information. 

1. Select 'Download Launch Files' from the Experiments page to open this form
2. Select the batch whose launch files you want from the drop down menu
 * Make sure you are logged in as the user you plan on launching the batch on HTCondor as, this is because the files generated will use the HTCondor directory associated with the logged in user
3. Hit submit, this should cause a BatchName.zip file to start downloading
4. SSH to your HTCondor submit node, unpack the files, and launch the jobs
 * `ssh username@submit-#.chtc.wisc.edu` where # is the submit node you have permissions to
 * `scp ~/Downloads/BatchName.zip username@submit-#.chtc.wisc.edu:/home/username/` this command will copy the launch files from your computer to the condor submit node
 * `unzip BatchName.zip` will unpack the files
 * See HTC's instructions for submitting jobs via a [DAG](http://research.cs.wisc.edu/htcondor/manual/current/2_10DAGMan_Applications.html#SECTION003104000000000000000)
 * Squall will provide the DAG in the top level of the files called `sweep.dag`

## Tags
Tags are used to add meta-data to other objects and link otherwise unrelated objects together. The intent is for the use Tags to serve as a means to provide an additional, easily query-able field to results in the database.

1. Fill out the name field, this will be the name of the Tag
2. Submit the Tag

# Submitting Results to Squall

1. Return to Squall, navigate to the Experiments page, and select 'Upload Results'
2. Under 'Upload Results' select the batch which these results correspond to
3. Upload the associated [JSON](https://en.wikipedia.org/wiki/JSON) results (`results.json`) returned from HTCondor
4. Submit
 * These results are now in the database and can be queried

#Querying Results
Once results are in the database, they can be access and analyzed via any application capable of connecting with [MongoDB](https://github.com/ikinsella/squall/wiki/Glossary#mongodb). To provide an example of this process, we have created an [example analysis notebook](https://github.com/ikinsella/squall/blob/master/Examples/Analysis/FibAnalysis.ipynb) which will walk you through the process of querying MongoDB and using some standard Python data analysis tools to visualize your results. 

#Specifying Parameters for a Batch
The parameters which specify the schema of a sweep are uploaded when creating a batch. The uploaded parameters file must be specified in a valid [YAML](https://en.wikipedia.org/wiki/YAML) file (.yaml or .yml) following the format described below. Squall will parse the specified paramters into individual [JSON](https://en.wikipedia.org/wiki/JSON) files, specifically named `params.json`, which will be delivered to the top level directory on the execute node for each job. The executable for a Job should make use of these parameters by explicitly reading and parsing `params.json`. For example, in Python the executable should utilize the [json](https://docs.python.org/2/library/json.html) module to read the params into a dictionary. Similarly, for MATLAB the executable should use a tool like [JSONlab](http://www.mathworks.com/matlabcentral/fileexchange/33381-jsonlab--a-toolbox-to-encode-decode-json-files) to load the parameters into a struct.

Uploaded parameter files should be structured following this example (courtesy of crcox's [condortools](https://github.com/crcox/condortools) repo):

Submitting the params file `example.yaml` will create a Batch consisting of six Jobs.

`example.yaml` uploaded by the user when creating a Batch: 
```yaml
A: 1
B: 2
C: [1,2]
D: [3,4]
E: [1,2,3]
F: [7,8,9]
ExpandFields:
    - [C,D]
    - E
```

`master.yaml` summary of all Jobs in the Batch:
```yaml
--- A: 1, B: 2, C: 1, D: 3, E: 1, F: [7, 8, 9] # Job 1
--- A: 1, B: 2, C: 2, D: 4, E: 1, F: [7, 8, 9] # Job 2
--- A: 1, B: 2, C: 1, D: 3, E: 2, F: [7, 8, 9] # Job 3
--- A: 1, B: 2, C: 2, D: 4, E: 2, F: [7, 8, 9] # Job 4
--- A: 1, B: 2, C: 1, D: 3, E: 3, F: [7, 8, 9] # Job 6
--- A: 1, B: 2, C: 2, D: 4, E: 3, F: [7, 8, 9] # Job 6
```

`params.json` file delivered to Job 1:
```json
{
 "A": 1,
 "B": 2,
 "C": 1, 
 "D": 3, 
 "E": 1, 
 "F": [7, 8, 9]
}
```

In `example.yaml`, a sweep scheme that involves several parameters (A-F) is being specified. More concretely, `example.yaml` dictates that for all jobs `A=1`, `B=2`, and `F=[7,8,9]`. Additionally, each job will get some combination of `C`, `D`, and `E` as defined by the `ExpandFields` special parameter.  In particular, `C` and `D` are linked such that some jobs will get `C=1` and `D=3`, while others will get `C=2` and `D=4`. Note that for a valid schema, all linked parameters must be lists of the same length (in this case 2). `E` is not linked with anything, so it should be crossed with `[C,D]` (which are linked, and so can be considered as a set). This creates a total of 6 jobs as there are three values of `E` crossed with two values of the linked parameters `C` and `D` (3 * 2 = 6).

#Writing Analyses For Squall and Condor
TODO: provide tips and resources on how to write code to play nicely with this system and HTCondor
In this scenario, one of your URLs would be to runtime environment for this code. 
 * CHTC's instructions for [MATLAB jobs](http://chtc.cs.wisc.edu/matlab-jobs.shtml)
 * CHTC's instructions for [R jobs](http://chtc.cs.wisc.edu/MATLABandR.shtml) 
 * CHTC's instructions for [Python jobs](http://chtc.cs.wisc.edu/python-jobs.shtml) 
 * Tips on compiling code/structuring directory for easy execution
 * How to read in params...
 * params provided in params.json and should be read in (python dict / matlab struct)
 * Suggestions: read in the data files name(s) from params to avoid hard coding anything in 
 * read out all data in a sinlge json file specifically names results.json
 * other files generated will be transfered back for manual collection, but not automatically aggregated 
 * if no results are to be put in json an empty file must be written out otherwise the lack of a file named results.json will signal that a job failed and halt the aggregation process.
 * suggest an intuitive structure for resutls as this is what you will be querying against in MongoDB ... fate in own hands...
 * always run a small test pilot jobs first to make sure everything in your code is working before deploying a large sweep... bugs happen to all of us but clean up can be a pain...
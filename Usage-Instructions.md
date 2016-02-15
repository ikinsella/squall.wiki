# Running the Squall Locally*
1. From the command line clone the repository 
<br />`git clone https://github.com/ikinsella/squall.git`
2. Change directory to flaskapp
<br />`cd squall/flaskapp/`
3. Make the python virtual environment 
<br />`make env`
4. Activate the virtual environment 
<br />`source env/bin/activate`
5. Create database and server
<br />`python manage.py createdb`
<br />`python manage.py server`
6. Open Chrome and navigate to localhost (http://127.0.0.1:5000/)
<br /><br />* You must use a Unix based OS

# Logging in and Creating a User
1. Log in with the username 'admin' and the password 'password'
2. Create a new user by navigating to the Create User tab<br />
 * For HTCondor Submit directory choose the directory on the HTCondor submit node that you intend to submit these jobs from
 * This must be the **full** path<br />
3. Logout of admin, and log in as the newly created user

# Using Squall to Create Condor Submission Files<br />
All names given to objects using Squall must be unique. 

## Algorithm <br />
### Algorithm
An algorithm is the analysis you want to run, similar to an equation. The solution should always be the same, but it can be implemented multiple ways. This could be difference in the code used to run the algorithm or different optimizations. An example of an algorithm is LASSO, there are multiple ways to implement this algorithm (optimization routine written in different languages, same routine modified slightly, etc.) but they should all yield relatively the same optimization.

1. Give the algorithm a name, description, and tags (optional)
 * This is for your own organization
2. Submit algorithm

### Implementation 
An implementation is the code necessary to run the specified algorithm.

1. Give the implementation a name and associated algorithm
2. Provide a link to the code on the SQUID proxy 
 * See HTC's instructions for putting files on [SQUID](http://chtc.cs.wisc.edu/file-avail-squid.shtml) 
 * This URL should be to a tar.gz file, which will be untarred later by Squall
3. Include a setup shell script, which will be run before the executable and used to setup the runtime environment
 * Can be used to move files around from the untarred source 
 * Can be used to setup environment variables
4. Add a path to the executable file that will be used 
 * This should be the path the executable in the code structure you submitted
 * HTC's instructions for [MATLAB jobs](http://chtc.cs.wisc.edu/matlab-jobs.shtml)
 * HTC's instructions for [R jobs](http://chtc.cs.wisc.edu/MATLABandR.shtml)
 * HTC's instructions for [Python jobs](http://chtc.cs.wisc.edu/python-jobs.shtml)
5. Give this implementation a description and add any tags you'd like
6. Submit Implementation 

## Data <br />
### Data Collection
A data collection contains multiple data sets. 
1. Give the data collection a name, description, and tags (optional)
 * This is for your own organization
2. Submit data collection 

### Data Sets
Data sets are pre-processed patient data to be analyzed. 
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

## Creating a Batch<br />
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
 *
### Download Launch Files 

### Upload Results 

## Creating Tags

# Submitting Results to Squall 
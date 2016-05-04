##Developer Tools
In order to contribute towards this project it is critical to be aware and fairly fluent with some useful development tools.  Most important among these is Git which is widely used for version control.  It allows many software developers to work on a project separately at the same time.  Additionally, it provides a backup of the code if you use a hosting service such as GitHub.

Another important tool for this project is [HTCondor](https://github.com/ikinsella/squall/wiki/Glossary#htcondor).  Although it is not strictly necessary to understand the inner workings of HTCondor, it will be helpful to have a working knowledge of [how to use and interact with the job scheduler](https://research.cs.wisc.edu/htcondor/manual/quickstart.html).

##Code Style
Our code follows the [model-view-controller (MVC) architectural pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller), which is used extensively for user interfaces, and also in [web applications](https://www.digitalocean.com/community/tutorials/how-to-structure-large-flask-applications).  The structure allows for clean separation between the user interface (the view) and the data (the model).  The controller is responsible for the interaction between the two.

##How to Contribute
If you found an issue with the project, please submit a new issue to the GitHub issues page.

To develop for this project, first clone the repository. To clone the repository click on the copy to clipboard button on the https://github.com/ikinsella/squall homepage. 

![](https://github.com/ikinsella/squall/blob/master/images/CopyToClipboard.png)

Then, in your desired folder, type ‘git clone’ followed by the address of the repo you cloned.  After that make a branch and do your development.  When you are finished with your development submit a pull request so your code can be reviewed. 

![](https://github.com/ikinsella/squall/blob/master/images/PullRequest.png)
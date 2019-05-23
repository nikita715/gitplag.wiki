Gitplag is a system for analyzing the similarity of source code in educational git repositories.

The system is designed to compare the contents of source code files which are located in forks of a repository. It supports github, gitlab and bitbucket repositories.

Graphql structure of the application api available at _/graphiql_.

### Workflow

1. Create a record of the repository and its parameters via the system api.

After the record is created, the contents of all the available repository branches and the contents of the branches from which pull-requests are created are loaded to the local storage.

2. Create a webhook in the repository settings of this git-service with the address _[public url of the server]/webhook/[git-service name]_, for example http://0.0.0.0:8080/webhook/github, and with push and pull_request events.

From this point on, all push events in the main repository will initiate loading the contents of the modified branch into the local storage, all pull request events will initiate loading the contents of the branch of another repository from which the pull-request is created.

3. Send a request to analyse a repository branch. A branch is a set of branches consisting of a branch of the main repository with the given name and branches of the fork repositories with the same name from which pull requests to the main repository are created.

The analysis report is returned in response to the request, or sent to the url address specified in the analysis request.

### Repository parameters
<table>
<tr>
<td>Parameter</td>
<td>Description</td>
<td>Values</td>
</tr>
<tr>
<td>name</td>
<td>Full repository name</td>
<td>[owner/name]</td>
</tr>
<tr>
<td>gitService</td>
<td>Git-service of the repository</td>
<td>GITHUB, BITBUCKET, GITLAB</td>
</tr>
<tr>
<td>analyser</td>
<td>Used analyzer</td>
<td>MOSS, JPLAG</td>
</tr>
<tr>
<td>language</td>
<td>Analysis language</td>
<td>JAVA, PYTHON, CPP, CSHARP, ...</td>
</tr>
<tr>
<td>branches</td>
<td>Names of branches whose contents are loaded into the system and which are subjected to periodic analysis</td>
<td></td>
</tr>
<tr>
<td>analysisMode</td>
<td>The level of completeness of the analysis results parsing</td>
<td>LINK, PAIRS, FULL</td>
</tr>
<tr>
<td>filePatterns</td>
<td>Regular expressions for managed file names</td>
<td></td>
</tr>
<tr>
<td>autoCloningEnabled</td>
<td>Should source files be automatically uploaded after webhook events</td>
<td>true, false</td>
</tr>
<tr>
<td>periodicAnalysis</td>
<td>Should periodic analysis be performed</td>
<td>true, false</td>
</tr>
<tr>
<td>periodicAnalysisDelay</td>
<td>Break between analyzes in minutes</td>
<td></td>
</tr>
</table>

### Analysis parameters
<table>
<tr>
<td>Parameter</td>
<td>Description</td>
<td>Values</td>
</tr>
<tr>
<td><b>name</b></td>
<td>Full repository name</td>
<td>[owner/name]</td>
</tr>
<tr>
<td><b>gitService</b></td>
<td>Git-service of the repository</td>
<td>GITHUB, BITBUCKET, GITLAB</td>
</tr>
<tr>
<td><b>branch</b></td>
<td>Branch name to analyse</td>
<td></td>
</tr>
<tr>
<td>analyser</td>
<td>Used analyser</td>
<td>MOSS, JPLAG</td>
</tr>
<tr>
<td>language</td>
<td>Analysis language</td>
<td>JAVA, PYTHON, CPP, CSHARP, ...</td>
</tr>
<tr>
<td>mode</td>
<td>The level of completeness of the analysis results parsing</td>
<td>LINK, PAIRS, FULL</td>
</tr>
<tr>
<td>responseUrl</td>
<td>URL to which the analysis result will be sent</td>
<td></td>
</tr>
</table>

By default, the repository parameters are used.
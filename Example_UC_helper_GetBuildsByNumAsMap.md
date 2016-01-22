##Select from a defined range of a Jenkins project builds

Here I provide an example of how to use the [`UC_helper_GetBuildsByNumAsMap`](https://github.com/imoutsatsos/jenkins-scriptlets/blob/master/UC_helper_GetBuildsByNumAsMap.groovy) scriptlet with an Active Choices parameter to display and select from a user-defined range of project builds. Note that the  [Active Choices](https://wiki.jenkins-ci.org/display/JENKINS/Active+Choices+Plugin) plugin was originally known as the Uno-Choice plugin, a name that is used in this page.
### Configuration
You start by adding  a new  UC-Dynamic Choice Parameter to your project.
In this example I call this parameter `DATA_RUN`

[[images/UC_helper_GetBuildByNumAsMap_001.jpg]]

As you see in this example, we specify the returned build range with two scriptlet parameters. Parameter `f` (for first) specifies the start range number  and parameter `l` (for last) the end range number. We also specify the `JOB_NAME` where we want to search using the `vSearchSpace` script parameter.

Note that you can specify a combined job search space with more than one job names if this is required by  your project. You simply need to supply a comma separated list of job names for the `vSearchSpace` parameter .

By default, the range map only includes builds tagged with the `SUCCESS` status

### Parameter Display
When rendered in the job submission form the Uno-Choice parameter will now display a list of successful build choices belonging to the specified job and build range. 

Note how the returned numbers in this range are not consecutive as not all of the builds were successful.

[[images/UC_BuildList_Success_001.jpg]]

### Build Parameter

Note that when the user selects one of the `DATA_RUN` parameter options and submits a build, the build is actually submitted with a parameter value representing the `key` of the selected option.

For example:

[[images/key_as_value.jpg]]

The scriptlet allows you to customize the display of the parameter choice options while maintaining an internally standardize way to represent the parameter value submitted to the build.
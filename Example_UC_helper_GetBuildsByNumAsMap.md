#Use `UC_helper_GetBuildsByNumAsMap` scriptlet to display a range of builds

Here I provide an example of how to use an Uno-Choice Dynamic Parameter control with the `UC_helper_GetBuildsByNumAsMap` scriptlet to display a range of builds in a drop down box.
## Configuration
You start by adding  a new  UC-Dynamic Choice Parameter to your project.
In this example I call this parameter `DATA_RUN`

[[images/UC_helper_GetBuildByNumAsMap_001.jpg]]

As you see in this example, we pass the range as the start (f parameter)  and end (l parameter) of the build numbers we want to include to the scriptlet and we specify the 'JOB_NAME' in the `vSearchSpace` script parameter
Note that you can specify more than one job names by supplying a comma separated list for the `vSearchSpace` parameter if this is required by  your project.
By default, the range map only inlcudes builds tagged with the `SUCCESS` status

## Parameter Display
When rendered in the job submission form the Uno-Choice parameter will display a list of successful build choices from the specified job and build range. Note how the returned numbers in this range are not consecutive as not all of the builds were successful.

[[images/UC_BuildList_Success_001.jpg]]
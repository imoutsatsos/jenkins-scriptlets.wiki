#### Scriptlets returning a list or a map

The following scriptlets return a groovy **list**  or **map**  structure and can be used with  [Active Choices](https://wiki.jenkins-ci.org/display/JENKINS/Active+Choices+Plugin) jenkins parameter to provide dynamic parameter options.

#### AC_React_ArtifactCollector
Returns a **map** of artifact_URL=artifact_Name from a specified build of a Jenkins project.
  * You can filter the artifacts by extension
  * The Active Choice selected artifacts are returned as URLs to the artifacts

#### getBuildByNumber_scriptlet
Returns a **list** of human read-able names for the builds of a specified Jenkins project. The list can act as a **surrogate 'Run-Type'** Jenkins parameter, but with the following advantages:
  * it can return builds within a user defined build number range
  * it has a customizable format
  * it can return builds with a certain build status (the default is SUCCESS)
  

#### UC_helper_detectFileType
Identifies a file extension and returns a fileType label.

Sometimes you want to autodetect a file type. Given a file extension, the scriptlet will auto-select one of predefined options such as IMAGE, BINARY, TEXT, HTML, CSV_TABLE, TSV_TABLE. By adding new options to the extensions arrays, additional file types can be detected.

#### UC_helper_getStaticPropertyKey
Returns a property key residing in a static properties file as a **list**. Usually the properties file is stored in the Jenkins userContent/properties folder

A single property value will generate a single Active Choice option value, while a comma separated value list will generated multiple option values.

#### UC_helper_GetBuildsByNumAsMap
Returns a **map** of build references (for one or more Jenkins jobs) within a specified build number range. Used in combination with [Active Choices](https://wiki.jenkins-ci.org/display/JENKINS/Active+Choices+Plugin) parameters it provides a human readable display value backed by a standardized reference build represented by the map key in the format `JOB_NAME#BUILD_NUMBER`.

Similarly to the `getBuildByNumber_scriptlet` (above)
  * it can return builds within a user defined build number range
  * it has a customizable format
  * it can return builds with a certain build status (the default is SUCCESS)

In addition
  * it can display user-friendly choice options while internally returning the map key as a build parameter. The map key is in a standardized build reference format (JOB#BUILD_NUMBER)

The JOB#BUILD_NUMBER format is used as the stanadard input parameter format to other scriptlets to generate additional build information

See [here](https://github.com/imoutsatsos/jenkins-scriptlets/wiki/Example_UC_helper_GetBuildsByNumAsMap) for details on a `UC_helper_GetBuildsByNumAsMap` usage example.

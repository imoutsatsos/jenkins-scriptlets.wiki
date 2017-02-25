## Other Scriptlets

The following scriptlets provide custom functionality that has proven useful in many of my projects. I will try to categorize them as best as i can.
### Build Scriptlets
#### copyJobConfig
* Finds and copies a specified job configuration (config.xml file) into the project workspace
* Works with the Cloudbees Folder plugin namespaces

### Post-Build Scriptlets
#### writeXMLProperties_scriptlet
  * Generates the XML file required for rendering a [Summary Display Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Summary+Display+Plugin) report.
  * The XML file generation is customized from a report configuration file
  * Report configuration properties and an example on the [wiki page](https://github.com/imoutsatsos/jenkins-scriptlets/wiki/Summary-Display-Configuration-Properties)
  * For more detailed usage instructions see my BioUno blog entry [Consistent Reports for Data Analysis](http://biouno.org/2014/07/07/Consistent-Reports-for-Data-Analysis)

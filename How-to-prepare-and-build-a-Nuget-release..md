# How to prepare and build a Nuget release

##Increment the version if necessary##
If the release includes a new project within the solution, increment the minor version number in Versioning/AutoAssemblyVersion.tt. If the release includes large scale changes to the API architecture or changes that will break existing code using the API, increment the major version number. In either case, set the date of the version change to the UTC date that the code base was built and packaged. Propagate the change to all projects within the solution by selecting 'Build | Transform All T4 Templates' within Visual Studio.  
**Note:** *This step is not necessary for updates to existing projects.*

##
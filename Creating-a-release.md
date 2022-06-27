# Creating a release

First, create a maintenance branch from master for the currently supported release if changing MATLAB-supported versions (R20XXx).

Next, create a new branch for this next release where changes will go.

Next, update the following files with the new versions:
* [info.xml](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/info.xml)
* [Contents.m](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/%2Badi/Contents.m)
* [Version.m](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/%2Badi/Version.m)
* [Contents.m](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/hdl/vendor/AnalogDevices/Contents.m)
* [genTlbx.m](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/CI/scripts/genTlbx.m)

Updating the default release in the Makefiles is probably a good idea too:
* [Makefile](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/CI/scripts/Makefile)

Update the [CI configuration](https://github.com/analogdevicesinc/TransceiverToolbox/blob/master/Jenkinsfile) to change the MATLAB and/or vivado release if applicable.

Update README if necessary to newer tool versions

Create a (squashed) merge commit into master.

Finally, tag this merged commit to create a release with an annotated tag. Once CI is finished, copy the generated MLTBX file(s) (and apps) to the release page. Update the release notes to match others if necessary.
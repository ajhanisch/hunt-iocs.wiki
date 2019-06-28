# Setting Output Directory
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_output.PNG)

This option allows you to specify a directory for all investigation results to be placed. If the directory passed in does not exist, the framework will create it for you.

- Each host will have a directory inside the configured output directory.
- Each hosts directory will contain a directory for all baseline results within a new timestamped directory each time the `[1] : Baseline remote hosts` option from the `[3] : Baseline Menu` is used on the remote hosts. 
- Each hosts directory will contain a directory for all file based IOCs discovered and downloaded from the remote hosts. This is meant to assist with aggregating file based IOCs for static and/or dynamic analysis.

### Output Directory Structure
The directory structure following an investigation looks like the following.

![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_output_structure.PNG)
This option allows you to collect/aggregate the files found during a [Hunt Menu](https://github.com/ajhanisch/hunt-iocs/wiki/Hunt-Menu) [Investigate File Based IOCs](https://github.com/ajhanisch/hunt-iocs/wiki/Investigate-File-Based-IOCs) hunt.

- Each host will have a directory inside the configured output directory.
- Each hosts directory will contain a directory for all baseline results within a new timestamped directory each time the `[1] : Baseline remote hosts` option from the `[3] : Baseline Menu` is used on the remote hosts. 
- Each hosts directory will contain a directory for all file based IOCs discovered and downloaded from the remote hosts. This is meant to assist with aggregating file based IOCs for static and/or dynamic analysis.

### Discovered File IOCs Download Results
![](https://github.com/ajhanisch/hunt-iocs/blob/master/images/setup_output_structure.PNG)
1. Move to the configuration of each slave that you want to enable the parallel execution on and add a label for this group of slaves

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/Set_label_for_jenkins_slave.jgp)

2. Move to the configuration of each job that you want to execute in parallel and set the label of the field "Restrict where this project can be run" with the label you gave to the group of slaves. Also, check the field "Execute concurrent builds if necessary".

![](https://github.com/yoss123/test-automation-repo/blob/master/test-automation/WikiPics/parallel_execution_of_jenkins_job.jpg)
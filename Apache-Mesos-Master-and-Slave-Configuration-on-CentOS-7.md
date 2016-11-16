# Step 1: Create a new VM in VCloud.
Create a mem (Mesos master) and mes (Mesos slave) server(s) using CMX/CAF 3.x Server Base Image Centos 7 V1 (Note - there is no specific Mesos template) template on Vcloud, use 'a1-dev-nnnYYY' for Dev. For QA use 'a1-qa-nnnYYY' public template for both.
Also use CMX/CAF 3.x Server Base Image Centos 7 V1 for External and Internal HAProxy
Use following puppet master: 
a1-dev-pms002cmx.lab.lynx-connected.com
Use following puppet environment:
Caf_Identity_Management
Before you power on the system, bump up the CPUs to 8 and memory to 16GB add a disk with 32GB, as described in Step 1 here. And add the csv file 
a1-dev-mem963-config.csv for a master node and change the csv name according to the VM name. Also in this config file ensure the zookeeper parameter has the master node ip address.
a1-dev-mes963f-config.csv for a slave node and change the name according to the VM name. Also in this config file ensure  the zookeeper, masterNodeIp parameters has the master node ip address, masterNodeFqdn has master's fully qualified domain name and mesosSlaveAttributes has the required Constraint Label.
Verify all other parameters value to ensure the required values are present and/or modify accordingly.
# Step 2: Verify the the mesos master and slave nodes using the below URLs:
mesos console: http://a1-dev-mem963.lab.lynx-connected.com:5050/#/  and marathon UI: http://a1-dev-mem963.lab.lynx-connected.com:8080/ui/#/apps
# Step 3: Power on the VM and login as root. And run the below command to puppet the node against the environment where the puppet code resides.
Puppet the node
 
puppet agent -t -v --environment=Caf_Identity_Management
 
# Step 4: Deploy the API and APP containers on the mesos-slave node.
Use the below sample json for API and APP deployment respectively on the mesos slave added.
api-mem963.json
app-mem963.json
Changes the parameters of the json such as constrains, service port, api and app ports and api and app urls according to the requirement.

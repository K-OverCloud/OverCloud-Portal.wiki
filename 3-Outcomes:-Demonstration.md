#Demonstration
SaaS OverCloud 결과물에 대한 데모 영상들을 정리한 곳입니다.
데모 영상의 경우, Youtube에 업로드가 되어 있어 링크로 대체합니다.

##2016
###GIST#1
1. OverCloud: Running Web-App-DB 3-tier SaaS Application over SaaS OverCloud
https://youtu.be/Of0p5JXB0a4

 SaaS OverCloud is overlay-based cloud concept for SaaS compatibility over hybrid and multi-site clouds. 
 This video deals with the topic which is 3-tier basic SaaS Application over SaaS OverCloud for OverCloud Orchestration. For it, we think of 3 process. To begin with, Dynamic Connection between OverCloud resources (Logical Clusters) and Services by Service Description. After we drew Workflow-based task graph using OpenStack Mistral, then deploy OverCloud Deployment (Logical Clusters, Tower, DataLake). We made 3-tier SaaS (Web, App, DB) over OverCloud based already made Service Description (Web = Wordpress, App = Nginx, DB = MySQL). Web, App, DB were container-based function (especially docker), did chain deployment using Docker compose.

2. OverCloud: Agent-based Resource Visibility (MultiView Framework)
https://youtu.be/Y_wh-ysPzQw

 SaaS OverCloud is overlay-based cloud concept for SaaS compatibility over hybrid and multi-site clouds. We suppose two Cloud to Open Playground for OverCloud, One is UnderCloud that is Collection of physical ICT resources consists of Hyper convergence boxes, the other is OverCloud, overlay-based cloud with consists of tower, logical clusters and DataLake.
 For Agent-based (p+v) Resource Visibility over OverCloud, deploy Intel Snap plugin to targeted boxes. One is pResource (UnderCloud ICT Resource, especially Baremetal), the other is vResource (Logical Clusters). Then Measurement & Collection using Snap plugin, those are iostat, df, meminfo, CPU, psutil (physical), libvirt (virtual). After deploying snap plugin, Sort data in InfluxDB, and Data visualization using Grafana.

NetCS Lab. (Networked Computing Systems Laboratory),
School of Electrical Engineering and Computer Science
Gwangju Institute of Science and Technology (GIST), Republic of Korea


###GIST#2
OverCloud: Composable Virtual Machine Migration
https://youtu.be/F7QzNlaL6Bw

VM Migration means movement of a virtual machine from one physical host to another. Before explain VM Migration, we suppose two words, OverCloud and UnderCloud. OverCloud is Functional cloud available to run guest virtual machines and workloads,  UnderCloud is Collection of physical ICT resources used to deploy test, manage, and update overcloud. For Composable UnderCloud Management for OverCloud, we run these processes in regular sequence.
 1. Send control message to take snapshot of VM.
 2. Send VM image file to Glance
 3. Download VM image file to local file system.
 4. Send VM image file to another site.
 5. Upload VM image into Glance.
 6. Send control message to create VM.
 7. Create VM.

Gwangju Institute of Science and Technology (GIST)
Wireless Networking and Security (WiSe) Lab
http://wits.gist.ac.kr


###KISTI
OverCloud: High Speed Data Transfer on Hybrid/Multi-site Cloud Environment
https://youtu.be/Gun4071vmOY

 SaaS OverCloud is overlay-based cloud concept for SaaS compatibility over hybrid and multi-site clouds.
 DTN (Data Transfer Node) is High speed & performance data transfer. This video deals with high speed data transfer over DTN in Multi-site Cloud Environment.

Korea Institute of Science and Technology Information (KISTI) Supercomputing Center
Dept. of Advanced KREONET Application Support


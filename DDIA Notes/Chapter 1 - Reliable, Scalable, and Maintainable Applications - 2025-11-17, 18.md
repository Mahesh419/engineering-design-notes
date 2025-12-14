Main 3 points to consider when designing systems.
1. Reliability - System should continue to perform the correct functionality even when faced with adversity. (software faults, hardware faults, human error, etc.)
2. Scalability - As the system grows in data volume, traffic, complexity there should be a reasonable way to deal with it
3. Maintainability - Over time different people are going to work on the application. Everyone should be able to work on the application productively.

Fault - When a component of the application starts behave different from its spec
Failure - Application as a whole stops giving the intended service.

** When building applications build fault tolerant mechanisms so that faults doesn't cause failures **

 ** Not important here. But sounds interesting. Therefore just taking a note **
RAID configurations
Combines multiple physical devices to improve data redundancy, performance or both
RAID 0 - Data split into multiple blocks and write into all of the disks. Faster reads and lot of space. But if a disk fails data is lost
RAID 1 - Data is written into minimum 2 disks mirroring each other. Faster reads since can read from either disk. Space is limited to max size of one disk
RAID 5 - Data is written to disks with something called parity information. Parity information is a mathematical calculation which can be used to reconstruct data in case of a device failure. Parity information for other disks is saved in each disk. Slow writes since having to calculate parity data but reliable
RAID 10 (1 + 0) - Combination of 1 and 0. Data is written into mirrored pairs. 

Scalability
- Load parameters - Needs to define what are the load parameters before thinking about scaling. Load parameter is what are the best choice of parameters we look at to decide when to scale. ex: requests per second, ratio of writes to read when it comes to db
- Once the parameters are identified we need to check how application behaves when load is increasing. This can be done in 2 ways.
	- When the load parameters are increased and keep the resources same and check how the application behaves
	- In order to maintain the same behaviour when load parameters are increased how much resources do we need.
- When measuring performance it is better to use percentiles rather than averages. Because average will not give you a good idea about how many users are experiencing the issues. But when using percentiles let's say 50th percentile is 500ms then half the requests received are handled within 500ms. To check for the outliers its best to check for 95th 99th and 99.9th percentiles. Sometimes these higher values like 99.99th percentile are not really valuable in terms of the return to fix because some cases are out of the devs hand like transmission issues, garbage collection pauses and etc. The effort fix these are much higher. These percentiles are related to what we see in SLAs as well.
- When using percentiles in practice its better to use a rolling window within like 10 mins and calculate the median and other needed percentiles and plot them

Latency vs Response time - These are not the same. Response time is what the client sees. Latency is the time a request is waiting to be handled.

Head of line blocking - Small number of slow requests holding up subsequent requests. Even the subsequent requests are faster they cannot be executed due to the slow requests blocking resources.

Maintainability
This is done by developing software with 3 design principles in mind.
1. Operability - Keep the application easy to run for operations teams
2. Simplicity - Keep the application simple for new engineers to understand and work. Abstractions are a great way to maintain simplicity
3. Evolvability - Easy to make changes to the application

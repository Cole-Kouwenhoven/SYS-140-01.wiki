# 1. What are the two things that RAID achieves?
* RAID provides more storage because you have more drives.
* It also provides better reading and writing speed because you can break up the file and read and write a file across multiple drives at the same time.
* Also, by having files on multiple drives it allows you to have your information be more secure and be less likely to be completely lost if there is a drive failure.
# 2. Which RAID configurations are used to protect DATA?
* You have a few different choices for protecting data through RAID. 
* RAID 1 copies data to two different drives at the same time. This means that if one drive fails there will be a backup of that data somewhere else on another drive. 
* There is also RAID 10 and that is when you have a mirrored set of disks, so this also has some fault tolerance. 
* RAID 5 is when you have blocks of data that are placed on alternating drives so that you have copies of the data on two different drives. The second copy is the parity block and so this means that you can rebuild information from a drive if it fails, but it is a slower way. It also is not the most reliable.
# 3. Which RAID configurations improve performance?
* RAID 0 has the best performance for reading and writing data.
* But RAID 0 does not have any fault tolerance, so it is not the best choice if you want to protect the information on the drives.
# 4. What is "fault tolerance"?
* Fault tolerance is the number of drives that can fail, and you are still able to recover the information that was stored on that drive that failed. 
* Some RAID configurations have more fault tolerance than others. 
* Generally, the higher fault tolerance the better because it means that there is a lower and lower chance of losing information. 

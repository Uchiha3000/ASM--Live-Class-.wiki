# ASM Architecture Overview

## Disk Groups

It is a logical entity. It is a part of ASM, it comprises n number of disks which we get from the storage team. It is used to hold the database physical file.

* Organize and manage related disks.

* Consists of one or more physical disks.

## ASM instances 

An ASM instance is different from an Oracle DB instance.

* Responsible for managing the ASM disk groups.

* Each ASM instance operates independently.

* Associated with a specific database instance or group of instances.

## ASM Disk Mirroring
* Ensure data redundancy and fault tolerance.

* Achieved through redundancy levels defined at the disk group level, such as

1. Normal redundancy (2-way mirroring) or
2. High redundancy (3-way mirroring).
3. External (not use Oracle ASM mirroring)
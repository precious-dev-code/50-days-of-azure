Day 8: Attach a Managed Disk to an Azure Virtual Machine

Objective

Attach an existing managed disk named "datacenter-disk" to an existing virtual machine named "datacenter-vm" as a data disk.

Environment

Cloud Provider: Microsoft Azure

Region: South Central US

Virtual Machine: datacenter-vm

Operating System: Ubuntu 22.04

Managed Disk: datacenter-disk

Disk Type: Standard HDD LRS

Disk Size: 30 GiB

Logical Unit Number (LUN): 0

Steps Performed

1. Opened the Azure Virtual Machines service.
2. Selected the existing virtual machine "datacenter-vm".
3. Navigated to the Disks section.
4. Selected Attach existing disks.
5. Chose the managed disk "datacenter-disk".
6. Assigned LUN 0.
7. Applied the changes.
8. Verified that the disk appeared under Data disks.

Verification

The Azure portal confirmed that one data disk was attached to the virtual machine.

The virtual machine remained in a Running state.

Technical Concepts Learned

Managed Disk: A storage resource provided and managed by Azure for virtual machines.

Data Disk: Additional storage attached to a virtual machine for application data and files.

LUN: Logical Unit Number. It identifies a data disk attached to a virtual machine.

Standard HDD LRS: A cost-effective hard disk storage option with locally redundant storage.

LRS: Locally Redundant Storage. Azure maintains multiple copies of data within a single data centre.

Outcome

Successfully attached the existing managed disk to the Azure virtual machine and verified the attachment through the Azure portal.

Progress

50 Days of Azure Challenge – Day 8 documented.

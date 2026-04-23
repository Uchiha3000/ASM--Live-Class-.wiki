# Concept of Patching ,Opatch, OPatch, lsinventory,version

## What is a Bug?

A bug is an error, flaw, or unintended behavior in software.

* It causes incorrect results or unexpected behavior
* Can affect performance, security, or functionality

👉 Example:
A query returns wrong data, or the database crashes under load — that’s a bug.

## What is a Patch?

A patch is a piece of software provided by the vendor (like Oracle) to fix bugs or improve the system.

* Fixes known issues
* May include security updates
* Can also improve performance or features

👉 Example:
Oracle releases a Release Update (RU) to fix multiple bugs and vulnerabilities.

## What is Patching?

Patching is the process of applying a patch to the software.

* Done using tools like OPatch in Oracle
* Updates the system without reinstalling everything
* Ensures the system is secure and stable

👉 Example workflow:

Download patch
Apply using OPatch
Verify installation

_**Patching is the process of applying updates (called patches) to software in order to fix bugs, close security vulnerabilities, and improve performance or stability. Instead of reinstalling the entire system, patching updates only the necessary components, ensuring the software remains secure, reliable, and up to date.**_


## How does Samsung handle patching?

**Ans:** Samsung company identifies a number of issues/problem which we are gonna call bugs. These bugs can be like, slowness of the phone, or app, screen issue, hung of apps, battery issue, old functionality, security, heating issue. After Samsung R&D team identifies the bug they create code which are gonna solve these problems. These patches of code is called patch. Now they release this patches over the network and we as user receive these patches. So when we install these patches to fix our bugs that is called patching.

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/08b056b5-7a1c-4034-9984-ce46edce04b5" />

## What is opatch and why is it necessary?

**Ans:** _OPatch is a utility tool provided by Oracle used to apply, rollback, and manage patches in Oracle software and Database._

_It is necessary because it ensures patches are installed correctly, helps resolve bugs and security issues, and maintains the integrity and consistency of the Oracle environment without requiring a full reinstallation._

For example, if we want to use Ms word, Excel, ppt we can't use it without MS office. Similarly, we can't apply patch without the help of Opatch.


## What is oracle patching?

**Ans:** The process of applying a patch to an Oracle software or DB via the utility tool named as Opatch is called patching.

## What is bundle patch?

**Ans:** A **bundle patch** is a collection of multiple fixes packaged together and released as a single patch by Oracle Corporation.

Instead of applying many individual patches, you apply one bundle patch that includes:

* Bug fixes
* Security updates
* Minor improvements

In short, it simplifies patching by combining several updates into one tested package, making maintenance easier and more reliable.

Oracle releases patch quaterly. Like January, April, July and October.

<img width="1658" height="766" alt="image" src="https://github.com/user-attachments/assets/24483f18-cdf1-4a67-93f2-7a11ee42dce4" />

## What was the last patch that was applied to the DB?

<img width="777" height="266" alt="image" src="https://github.com/user-attachments/assets/55108573-bddd-4d4d-abb4-3e2c3aa890d1" />

Ans: It's 19.3.0.0 you can see it from here.

## How to check your opatch version?

code: 
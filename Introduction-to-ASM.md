# Introduction to ASM

## Steps needed for the installation of ASM

1. Creation of Machine 

2. Operation System installation- 7.9 or 9.5(the latest version)

[In 7.9 we will install ASM using **asmlibs** utiliy]

[In 9.5 or higher we will install ASM using **udev**]

3. Prerequisites for Grid 

4. Configure oracle ASM

5. Install the software

6. Configure the ASM Disk group

7. Install the Oracle Software

8. Install the Database

## How to check the Operating System version that is installed?
code: `cat /etc/os-release`

<img width="555" height="421" alt="image" src="https://github.com/user-attachments/assets/9600eb87-3e40-4e22-8526-5d64f7390b6a" />

## How to check the my name kernel version of this Oracle LINUX?
code: `uname -a`

**or**

code: `uname -r`

<img width="1317" height="125" alt="image" src="https://github.com/user-attachments/assets/fcc72c97-5d4a-469d-8853-8b7eb86fed46" />

## How to check the number of CPU's?
code: `lscpu`

<img width="1591" height="574" alt="image" src="https://github.com/user-attachments/assets/386600bf-a930-47f6-a9c3-1f157e019029" />

## How to check the memory?
code: `free -g`

[g is for GB (Giga Bytes) ]

<img width="833" height="112" alt="image" src="https://github.com/user-attachments/assets/b828e499-ba7a-44b6-a510-eac733057533" />

As you can see the total memory allocated is 3GB.  

## Prerequisites for ASM using ROOT user

For logging in as root user code: `su root`

[password is oracle]

<img width="868" height="62" alt="image" src="https://github.com/user-attachments/assets/65e452a9-8001-479e-8368-fb31dcc6ae47" />


### 1. Preparing your LINUX system for installing Oracle Database 19c

This code is a pre-installation package provided by Oracle to prepare your Linux system for installing Oracle Database 19c (and ASM/Grid as well).

code: `yum install -y oracle-database-preinstall-19c`

<img width="947" height="97" alt="image" src="https://github.com/user-attachments/assets/d1227f60-e68f-4c00-8459-e69c9669103f" />

### 2. Installation of Prerequisites of Oracle ASM required since we are using asmlibs utility

code: `yum -y install oracleasm*`

This will install the oracle ASM support and many libs function. This will also create the libs services

<img width="1684" height="749" alt="image" src="https://github.com/user-attachments/assets/a1f023fe-33cb-4ffd-bac1-73319e62bcaa" />

### 3. Installation of Kmod function

code: `yum -y install kmod-oracleasm*`
# Features

- XO is a feature rich, flexible middleware framework for File transfer integration that can easily be enhanced or extended
- It is agnostic of COTS Products it is integrated with
- XO provides a standard consistent solution that can be used to replace in-house developed Orchestration products in a consistent way
- It provides a clear path to remediate all of the current crop of Middleware File Transfer services onto a single Integration platform.
- XO will simplify the removal of Axway products from the DWP estate and introduces a simple COTS product switching capability. (Cost of ownership reduction)
- Integrated with the following COTS products:
  - Axway CFT
  - Axway Gateway
  - Boldon James Impart
  - SFTPPlus Server
  - SFTPPlus Client
  - eNDI
  - Universal Transfer Manager
  - Connect::Direct
- Additional COTS product can easily be integrated with little or no change to XO
- Platform Independent – Tested on: 
  - Linux 
  - Unix
  - Windows
  - Mac OSX
- Runs as a system service regardless of Platform
- In Built SQLite 3 database so no expensive COTS Database required
- Reduces development time and frees up technical staff as configuration can be performed by non-technical staff.
- Fully Scalable - Capable of running as part of an Active/Active cluster (Experimental)
- Free standing GUI Configuration Client known as XO Navigator that provides a simple tool for managing the configuration of Routing/Protocol conversion.
- Provides a visual map of routing rules
- Free standing application that can be used to create database configuration for all XO services across the integrated estate

<IMG>

- Seamless integration of COTS File Transfer products using simple prototype definitions – Any File Transfer product that has a command line interface can easily be integrated with XO. The example below is integrated with SFTPPlus and Axway CFT.

<IMG>

- Quickly deploy new routes for all connected XO servers and increase flexibility and routing in real time. (Experimental)
- Simple endpoint configuration via XO Navigator.

<IMG>

- Multi-Threaded – uses a configurable number of worker threads to process workflow tasks and transfers. In the example below 10 Workflow and 10 Transfer processes will be spawned handle the work

<IMG>

- Full transfer prioritization using priority queue mechanisms. This means that transfers that have a High Priority assigned to them will be processed first by XO through any workflow and file transfer process. There is no limit on the number of priorities made available through XO, but in the example below we have just 3:

<IMG>

- Can be configured to send the same file to multiple endpoints. In the example below the route has no Workflow process but sends the file to 3 destinations. Destinations can simply be added or removed when required

<IMG>

- Multiple workflow functions:
  - Support for a variety of file name renaming/ transformation functions
  - Support for Anti-Virus checking of files – Integrated with McAfee VirsuScan Command line, but will support any AV product with a command line interface
  - File check-summing. This can be used to produce a checksum file containing the sum of a single file are all files in an archive. The original file(s) and the sum file are then archived into a tar.gz and zip before being transferred.
  - Encryption/Decryption – Integrates with PGP Command Line but could be modified to work with GPG or other suitable mechanism. XO can be used to encrypt a file or decrypt a file as part of a transfer.
  - Compression/Decompression of tar.gz and zip archives.
  - File splitting and merging
  - Line End Conversion (Dos to Unix, Unix to Dos conversion)
- List of workflow functions are listed below:

<IMG>

- Workflow functions when used together can provide powerful solutions to issues that arise in a middleware file transfer integration services
- Collection of Management Information relating to XO processing, transfer and Physical Server utilization:
  - CPU utilization as both a percentage and CPU times
  - Memory usage
  - Swap memory usage
  - Disk usage
  - Disk I/O
  - Network I/O 
- Collection and logging of File Transfer statistics – include Size of file, time taken to transfer the file etc. 
- Housekeeping function allows automated management of temporary files
- Exit processing enables execution of non-transfer related tasks as part of the workflow processing. The allows use of data transformation via eGate or Informatica 
XO has an inbuilt task scheduler, which removes the reliance on external cron mechanisms. It is used to schedule monitor processes that detect files for processing and also allows the scheduling of management tasks such as Housekeeping or MI collection. The scheduled tasks are configured vi XO Navigator:

<IMG>

- Effective logging of events to component specific log files that provide the detail required by systems management software.
- Inbuilt FTP, FTPS, SFTP client which can be used to reduce cost of COTS products
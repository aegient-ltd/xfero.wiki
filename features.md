# Features

XferO is a feature rich, flexible orchestration framework for File transfer integration that can easily be enhanced or extended. XferO provides a standard consistent solution that can be used to replace in-house developed Orchestration products in a consistent way

## File Transfer Products and Protocols

- Agnostic of COTS Products with which it integrates
- Integrated with the following COTS products:
  - Axway CFT
  - Axway Gateway
  - Boldon James Impart
  - SFTPPlus Server
  - SFTPPlus Client
  - eNDI
  - Universal Transfer Manager
  - Connect::Direct
- Supports the following Protocols:
  - FTP/FTPS
  - SFTP
  - PeSIT
  - NIFTP
  - eNDI/MQ
- Additional COTS product and protocols can easily be integrated with little or no change to XferO

## Operating Systems
- Platform Independent – Approved on: 
  - Linux 
  - Unix
  - Windows
  - Mac OSX
- Runs as a system service regardless of Platform

## Configuration

- Routing configuration is held in an SQLite database so no expensive COTS database is required
- Free standing GUI Configuration Client known as XferO Navigator that provides a simple tool for managing the configuration of Routing/Protocol conversion.
- Provides a visual map of routing and configuration
- Seamless integration of COTS File Transfer products using simple prototype definitions – Any File Transfer product that has a command line interface can easily be integrated with XferO. The example below is integrated with SFTPPlus and Axway CFT.
- Simple endpoint configuration via XferO Navigator.
- Can be configured to send the same file to multiple endpoints. In the example below the route has no Workflow process but sends the file to 3 destinations. Destinations can simply be added or removed when required

## General
- Reduces development time and frees up technical staff as configuration can be performed by non-technical staff.

## Performance

- Fully Scalable - Capable of running as part of an Active/Active cluster (Experimental
- Free standing application that can be used to create database configuration for all XferO services across the integrated estate
- Quickly deploy new routes for all connected XferO servers and increase flexibility and routing in real time. (Experimental)
- Multi-Threaded – uses a configurable number of worker threads to process workflow tasks and transfers. In the example below 10 Workflow and 10 Transfer processes will be spawned handle the work.
- File transfer prioritisation (Commercial Version only)

## Add Workflow to File Transfer

- Multiple workflow functions:
  - Support for a variety of file name renaming/transformation functions
  - Support for Anti-Virus checking of files – Integrated with McAfee VirsuScan Command line, but will support any AV product with a command line interface (Commercial Version only)
  - Add a check-sum file to the transferred file (Commercial Version only)
  - File encryption/decryption (Commercial Version only)
  - Compression/Decompression of tar.gz and zip archives (Commercial Version only)
  - File splitting and merging (Commercial Version only)
  - Line End Conversion (Dos to Unix, Unix to Dos conversion)
- Workflow functions when used together can provide powerful solutions to issues that arise for file transfer integration services

## System Management and Management Information

- Collection of Management Information relating to XferO processing, transfer and Physical Server utilization (Commercial Version only):
  - CPU utilization as both a percentage and CPU times
  - Memory usage
  - Swap memory usage
  - Disk usage
  - Disk I/O
  - Network I/O 
- Collection and logging of File Transfer statistics – include Size of file, time taken to transfer the file etc.
- Housekeeping function allows automated management of temporary files
- Effective logging of events to component specific log files that provide the detail required by systems management software.


## Integration with Transfrormation Services

- Enables execution of non-transfer related tasks as part of the workflow processing. The allows use of data transformation engines 

## Scheduling

- Inbuilt task scheduler, which removes the reliance on external cron mechanisms. It is used to schedule monitor processes that detect files for processing and also allows the scheduling of management tasks such as Housekeeping or MI collection.
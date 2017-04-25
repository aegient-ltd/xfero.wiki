# Xfero Navigator

## Introduction

Xfero Navigator is a freestanding application that enables operators/developers to manage databases for any number of Xfero installation.

## Xfer Navigator Main Screen
This is the main screen that is presented when Navigator is loaded. It is made up of three list boxes that contain Route, Workflow and Transfer details.

<IMG>

On loading, the screen will open with just the Route list box populated. If a Route is selected from the list, its associate Workflow and Transfer Targets will be shown.

Each of the list boxes have Add, Edit and Delete buttons which allow items in the Route, Workflow and Transfer Targets to be managed.

Xfer Navigator has three Menus:
- Management Functions
- Schedule Management
- Help

These menus have the following options:

**Management Funtions**

<IMG - Management Funcs>

**Schedule Management**

<IMG Schedule Management>

**Help**

## Route Management

Routes can be added, modified and deleted from the Xfero Navigator main window.

**Add a Route**

Routes are added by clicking the add button directly under the Route list box. This will result in the following dialogue box being opened:

<IMG - Route>

- The ‘Route ID’ is auto generated.
- The ‘Active’ check box allows a Route to be Active or Inactive. If a Route is Inactive, it will not be processed by Xfero and transfers will NOT be initiated.
- The ‘Priority’ drop down list enables a Priority to be assigned to the transfer. Xfero will process file transfers in Priority order. So if a Route is1.assigned a High Priority it will be processed by Xfero before a Route which has a Lower Priority.
- The ‘Monitored Directory’ entry field is used to inform Xfero which directory to monitor for files to be processed by this Route.
- The ‘Filename Pattern’ entry field is used to provide a Regular Expression to Xfero that it uses to match files to be processed by this Route. The Regular Expression can be simple or complex as is required to ensure only the required file is matched and selected for processing by Xfero.

**Modify a Route**

A Route can be modified for many reasons including rectifying errors, de-activating the route, modifying the priority of the transfer etc.

To edit an existing Route, it must first be selected in the Route List Box on the Xfero Navigator main window before clicking the Edit button below the Route List Box.

<IMG Manage route>

With the exception of the Route ID, any items on the dialogue can be modified as required.

**Delete a Route**

A Route can be deleted directly from the Xfero Navigator main window. To delete an existing Route, it must first be selected in the Route List Box on the Xfero Navigator main window before clicking the Delete button below the Route List Box.

If a Route has Workflow and Transfer Targets associated with it when it is deleted, the associated Workflow and Transfer Targets will also be deleted.

## Workflow Management

Workflow can be added, modified and deleted from the Xfero Navigator main window. Workflow allows Xfero to perform specific tasks on the file ranging from simple file name manipulations to encryption/decryption of the file. For further information on Workflow Functions, see the section on Functions below.

**Add a Workflow Item**

Workflow Items are added by clicking the add button directly under the Workflow list box. This will result in the following dialogue box being opened:

<IMG Manage Workflow>

- The ‘Function’ drop down list allows functions to be selected that are performed by Xfero. 
- The ‘Run Order’ entry field is used to inform a running order to Xfero. Multiple Workflow Items can be assigned to a Route, chaining functions to achieve the desired workflow for a particular file.
- The ‘Function Arguments’ entry field is used to provide the required parameters to the Workflow function.
- Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Modify a Workflow Item**

A Workflow Item can be modified for many reasons including rectifying errors, modifying the run order, changing arguments etc.

To edit an existing Workflow Item, it must first be selected in the Workflow List Box on the Xfero Navigator main window before clicking the Edit button below the Workflow List Box.

<IMG Manage Workflow item>

- Any items on the dialogue can be modified as required.
- Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Delete a Workflow Item**

A Workflow Item can be deleted directly from the Xfero Navigator main window. To delete an existing Workflow Item, it must first be selected in the Workflow List Box on the Xfero Navigator main window before clicking the Delete button below the Workflow List Box.

## Transfer Target Management

Transfer Targets can be added, modified and deleted from the Xfero Navigator main window. Transfer Targets allows Xfero to transfer files to specific partners. A Route can have Zero, One or Multiple Transfer Targets, meaning that the same file can be transferred to multiple applications.

**Add a Transfer Target**

Transfer Targets are added by clicking the add button directly under the Transfer Target list box. This will result in the following dialogue box being opened:

<IMG - Manage Xfer Targets>

- The ‘Select COTS Prototype’ drop down list allows Transfer Prototypes to be selected that are used by Xfero to create a specific transfer request.
- The ‘Select Target Partner’ drop down list allows the partner to which the file it to be sent to be selected. This is used by Xfero to modify the COTS Prototype selected in the previous step.
- The ‘Select Del-Source’ drop down determines if Xfero is to delete the source file from the server post transfer. This parameter should only be set to ‘Yes’ for FTP, FTPS and SFTP transfers that are performed using supplied Xfero Transfer client functionality. For Managed file transfers such as Axway CFT or Boldon James Impart, this field should always be set to ‘No’ as file deletion should be performed by the COTS product used for the transfer.
- Once the three drop down selections have been made, the ‘COTS Prototype’ and ‘Command’ entry fields are populated by clicking the ‘Generate’ button.
- Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Modify a Transfer Target**

A Transfer Target can be modified for many reasons including rectifying errors, changing the COTS product used to perform the transfer etc.

To edit an existing Transfer Target, it must first be selected in the Transfer Target List Box on the Xfero Navigator main window before clicking the Edit button below the Transfer Target List Box.

<IMG Transfer Targets>

- Only the three drop down boxes should be modified by making the appropriate selections. Once a change has been made, the ‘Generate’ button should be clicked to modify the COTS Prototype and the Command to reflect the changes made.
- Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Delete a Transfer Target**

A Transfer Target can be deleted directly from the Xfero Navigator main window. To delete an existing Transfer Target, it must first be selected in the Transfer Target List Box on the Xfero Navigator main window before clicking the Delete button below the Transfer Target List Box.

## Xfero Navigator Menus

### Management Functions

**Partners**

The Partners dialogue presents details of partners to which Xfero can transfer files. 
The dialogue has a ‘Partner Sites’ list box which present the partners that have been configured within Xfero and to which Xfero can send files.

From this dialogue Partners can be added, modified and deleted.

<IMG Partners>

**Add a Partner**

To add a partner the details must be entered in the various entry fields. NOTE: Some of these fields are specific to COTS products and are only required if that particular COTS product is used by the Partner.

*Partner Entry Fields:*

Entry Field             | Description
-------------------------|-------------------------
Service Name | Holds the partner service name such as CMS, JSA, GFTS_GSI etc
Description | Holds a description of the partner site.
COTS Product | Holds the name of the COTS product being used - e.g. BJI, CFT, FTSPS
System ID | This comprises the Partner name for CFT, the Remote System for BJI and FTP Common Name
Code | Specifically for BJI and will indicate the type of transfer to perform: B = Binary or T = Text
Mode | Specifically for BJI. Details the mode of the transfer can be W = Write or R = Read
Xfero Username | Specifically for BJI. Holds the Username used to perform the transfer
Xfero Password | Specifically for BJI. Holds the Password of the user used to perform the transfer
Partner Username | Specifically for BJI & FTPS. Holds the Remote Username of the user on the remote system. NOTE: (For VME this item holds REMOTEUSER/PID)
Partner Password | Specifically for BJI & FTPS. Holds the Remote Password for the user on the remote system.
CA Certificate | Specifically for FTPS. Holds the location of the CA Certificate used by SFTPPlus for TLS secured sessions
Certificate Bundle | Specifically for FTPS. Holds the location of the Partner Certificate Bundle used by SFTPPlus for TLS secured sessions 
Control Port | Specifically for FTPS. Holds the FTP Control Port number - 21, 12021 etc. (Depends on which ports have been allocated when SFTPPlus was installed)
IDF | Specifically for CFT. Holds the IDF to be used for the transfer
Parm | Specifically for CFT. Holds the PARM which was allocated for this endpoint
PGP Pub Key | PGP Public Key

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update Partner**

To edit an existing Partner, it must first be selected in the Partner Sites List Box. This will populate the fields on the dialogue:

<IMG Partner>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a Partner**

To delete an existing Partner, it must first be selected in the Partner Sites List Box. This will populate the fields on the dialogue:

<IMG Partner>

This will enable the ‘Delete’ button should the record be deleted. THIS MUST BE USED WITH CARE!

If a Partner record is deleted a cascade delete will be performed on any Transfer Targets that have been configured for the delete Partner. So you need to be absolutely certain before deleting Partner records.

### COTS Patterns

The COTS Patterns dialogue presents Prototypes or Transfer Models that Xfero uses to build transfer commands. 
The dialogue has a ‘COTS Pattern Prototypes’ list box, which present the Prototypes that have been configured within Xfero that Xfero uses to initiate transfers.

From this dialogue COTS Prototypes can be added, modified and deleted.

<IMG COTS>

**Add a COTS Pattern**

To add a COTS Prototype the details must be entered in the various entry fields. 

*COTS Pattern Entry Fields:*

Entry Field             | Description
-------------------------|-------------------------
COTS Product | Holds the name of the COTS Product
Pattern Name | Holds an identifying pattern name for the prototype specified. Must be unique.
COTS Prototype | Hold a COTS transfer command prototype. This details the format of the command call and will contain elements to be replaced during the creation of a new route and others that are to be replaced during workflow execution.

Example Prototype: 
`cftutil send part=[PARTNER_REMOTE_SYSTEM_ID], idf=[PARTNER_IDF], fname={File_to_Send_with_Path}, nfname={Remote_File_Name}`

Parameters contained in [ ] are replaced at route creation time using information from the Partner record.
Parameters contained in { } are replaced at runtime.

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update a COTS Prototype**

To edit an existing COTS Prototype, it must first be selected in the COTS Pattern Prototypes List Box. This will populate the fields on the dialogue:

<IMG COTS>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a COTS Prototype**

To delete an existing COTS Prototype, it must first be selected in the COTS Pattern Prototypes List Box. This will populate the fields on the dialogue:

<IMG COTS>

This will enable the ‘Delete’ button which can be used to delete the record. THIS MUST BE USED WITH CARE!

If a COTS Prototype record is deleted a cascade delete will be performed on any Transfer Targets that have been configured for the deleted COTS Prototype. So you need to be absolutely certain before deleting COTS Prototype records.

### Transformation Functions

The Transformation Functions dialogue presents Functions that can be performed as part of an Xfero workflow. This dialogue provides a reference to the user of Xfero Navigator and as a reference. Modifications to functions do not modify configured workflows.

The dialogue has a ‘Functions’ list box that present the various functions that have been configured within Xfero.
From this dialogue Functions can be added, modified and deleted.

<IMG FUNCS>

**Add a Transformation Function**

Entry Field             | Description
-------------------------|-------------------------
Function Name | Holds the name of the function/method
Description | Holds a description about what the function does and how to use it
Class | Name of the Class
Prototype | Holds a prototype of parameters to be passed to the function.

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update a Transformation Function**

To edit an existing Transformation Function, it must first be selected in the Functions List Box. This will populate the fields on the dialogue:

<IMG Xform>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a Transformation Function**

To delete an existing Transformation Function, it must first be selected in the AV COTS Pattern Prototypes List Box. This will populate the fields on the dialogue:

<IMG Xform>

### Priority Levels

The Priority Levels dialogue presents Priorities that can be assigned to Transfers to determine the order by which transfers are processed through Xfero. 

The dialogue has a ‘Priorities’ list box, which present the Priorities that have been configured within Xfero that it uses to prioritize Workflow and Transfer processing.
From this dialogue Priorities can be added, modified and deleted.

<IMG PRIORITY>

**Add a Priority**

To add a Priority the details must be entered in the various entry fields. 

Entry Field             | Description
-------------------------|-------------------------
Level | Holds the name of the AV COTS Product
Detail | Holds an identifying pattern name for the prototype specified. Must be unique.

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update a Priority**

To edit an existing Priority, it must first be selected in the Priorities List Box. This will populate the fields on the dialogue:

<IMG PRIORITY>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a Priority**

To delete an existing Priority, it must first be selected in the Priorities List Box. This will populate the fields on the dialogue:

<IMG PRIORITY>

This will enable the ‘Delete’ button that can be used to delete the record. 

### Control

The Control dialogue presents Xfero status and runtime details. The dialogue has an ‘Xfero Control’ list box, which present the Xfero Control record.

From this dialogue the Xfero Control can be added, modified and deleted.

<IMG CONTROL>

**Add a Control**

There is only ever one Control record that Xfero uses, and the record must always be created with a status of ‘STOPPED’. The other details must be entered in the various entry fields. 

*Control Entry Fields*

Entry Field             | Description
-------------------------|-------------------------
Control Status | Holds the value 'RUNNING', 'STOPPING' or 'STOPPED' which indicates the status of the Xfero service. (RUNNING = Xfero is active; STOPPING = A Stop request has been submitted to Xfero. Xfero is waiting for all running jobs to complete STOPPED = All Xfero Processes are shut down. When a database is being configured this value should always be set to STOPPED)
PGP Private Key | Xfero’s PGP Private Key
PGP Passphrase | Xfero’s Passphrase
Num of Threads | The value used by Xfero monitor to determine the number of workflow and transfer threads to create.

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update a Control**

To edit an existing Control record, it must first be selected in the Xfero Control List Box. This will populate the fields on the dialogue:

<IMG CONTROL>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a Control**

To delete an existing Control record, it must first be selected in the Xfero Control List Box. This will populate the fields on the dialogue:

<IMG>

This will enable the ‘Delete’ button that can be used to delete the record. 

## Schedule Management

### Scheduled Tasks

The Schedule Task dialogue Scheduled Events or Tasks that Xfero uses to initiate specific jobs at scheduled times. Xfero implements a Cron-like scheduler that supports all the scheduling capabilities of Cron.

The dialogue has a ‘Scheduled Tasks’ list box, which present the Scheduled Jobs that have been configured within Xfero.

From this dialogue Scheduled Tasks can be added, modified and deleted.

<IMG>

**Add a Scheduled Task**

To add a Scheduled Task the details must be entered in the various entry fields. 

*Scheduled Task Entry Fields:*

Entry Field             | Description
-------------------------|-------------------------
Task Name | Holds the name of the scheduled task
Function | Holds the function name of the script that is to be performed by the task e.g. housekeeping
Year | Holds a 4-digit year number
Month | Holds a month number (1-12)
Day | Holds the day of the month (1-31)
Week | Holds an ISO week number (1-53)
Day of Week | Holds a number or name of weekday (0-6 or mon, tue, wed, thu, fri, sat, sun)
Hour | Holds an hour (0-23)
Minute | holds a minute (0-59)
Second | Holds a second (0-59)
Arguments | Holds arguments that are passed to the function call. e.g. /Xfero/processing, ^.*, 0.02, True
Active | 1 = Active, 0 = Disabled. This flag allows the scheduled task to be activated or deactivated

Having added the required fields, Clicking the ‘OK’ button will create the record and clicking the ‘Cancel’ button will return you to the Xfero Navigator without change.

**Update a Scheduled Task**

To edit an existing Scheduled Task, it must first be selected in the Scheduled Task List Box. This will populate the fields on the dialogue:

<IMG>

The entry fields can then be modified as required before clicking the ‘Update’ button to commit the change or the ‘Cancel’ button to reject the change.

**Delete a Scheduled Task**

To delete an existing Scheduled Task, it must first be selected in the Scheduled Task List Box. This will populate the fields on the dialogue:

<IMG>

This will enable the ‘Delete’ button that can be used to delete the record. 

## Help

### Xfero Help

This will open a PDF file which contains help information about Xfero.

### About Tickbox SMC Limited

Launches information about Tickbox SMC Limited

<IMG>

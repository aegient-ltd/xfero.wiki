# Workflow

## Description

The workflow thread retrieve items of work from the Input Priority Queue and having performed the workflow, it puts the work to the Output Priority Queue.

A workflow thread will read from the Input Queue in Priority Order with 1 being High and therefore processed first and 999 being low and processed last.

The workflow threads have been cast so as to make interactions easy. 

The work retrieved from the input queue contains the following items:

Item              | Description
------------------|---------------------------------
Priority | The priority assigned to the route
Route ID | Route ID from the Xfero_Route table
File Name | Working file name
Original File Name | Original file name 
Xfero Token | Unique logging token

### Usage Notes 

The workflow thread will poll the Input Queue until it receivs a ‘None’ record, indicating that there is no further work to be done. At which point the workflow thread will terminate.

## Process Flow
# Transfer

## Description

The xfer thread retrieve items of work from the Output Priority Queue and initiates file transfers to the sites specified in the Xfero_Xfer table.

A xfer thread will read from the Output Queue in Priority Order with 1 being High and therefore processed first and 999 being low and processed last.

The xfer threads have been cast so as to make interactions easy. 

The work retrieved from the output queue contains the following items:

Item                    | Description
------------------------|--------------------------
Priority | The priority assigned to the route
Route ID | Route ID from the Xfero_Route table
File Name | Working file name
Original File Name | Original file name 
Xfero Token | Unique logging token

## Usage Notes

The xfer thread will poll the Output Queue until it receives a ‘None’ record, indicating that there is no further work to be done. At which point the xfer thread will terminate.

## Process Flow
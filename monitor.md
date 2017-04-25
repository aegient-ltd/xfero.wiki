# Monitor

## Description

This function initiates a monitor task. It’s primary purpose it to get a list of directories and filename patterns by querying the Xfero_Route table to select rows from the table.

It is also responsible for starting workflow and xfer worker threads, so first it needs to access the Xfero_Control table to get the number of threads it is required to startup.

It then create 2 Priority Queues which are used to allocate work items to the Workflow threads and the Xfer threads.

Next active routes are retrieved from the Xfero_Route table and a lock acquired on the monitored directory to ensure that other instances of Xfero running on another node can not access the directory.

A list of files that match the filename pattern is retrieved. If no files are found to match the pattern, the monitor task will process the next route record. Once the rows are exhausted the monitor will simply terminate.

When files are found, they will be moved to a transient directory in readiness for processing.

Details of the file to be processed are then put to the Priority Queue for processing by the Workflow threads.

## Usage Notes

Creates queues, starts output and worker processes and puts workflow tasks to the input queue.

It creates the input and output queues. These are Priority Queues, with a limit of 50% more than the number of workers to avoid locking up too much memory in buffered objects.

Workflow threads get from the input queue and put to the output queue. The control thread then simply keeps the input queue loaded as long as long as it has work to do before sending the None values required to shut the worker threads down. Once the input queue is empty, the thread terminates.

## Process Flow

<IMG>

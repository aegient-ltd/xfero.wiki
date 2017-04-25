# Scheduler

## Description

This function is an in-process task scheduler that lets you schedule functions (or any other python callables) to be executed at times of your choosing.

It replaces the reliance on externally run cron scripts for long-running applications such as Xfero. 

## Features

- No (hard) external dependencies
- Cron-like scheduling

## Cron-style Scheduling

You can specify a variety of different expressions on each field, and when determining the next execution time, it finds the earliest possible time that satisfies the conditions in every field. This behavior resembles the Cron utility found in most UNIX-like operating systems.

You can also specify the starting date for the cron-style schedule through the start_date parameter, which can be given as a date or datetime object or text.

Unlike with crontab expressions, you can omit fields that you don't need. Fields greater than the least significant explicitly defined field default to \* while lesser fields default to their minimum values except for week and day_of_week which default to \*. 

For example, if you specify only day=1, minute=20, then the job will execute on the first day of every month on every year at 20 minutes of every hour.

Available Fields   |   Description
--------------------|--------------------------------------
year | 4-digit year number
month | month number (1-12)
day  | day of the month (1-31)
week | ISO week number (1-53)
day_of_week | number or name of weekday (0-6 or mon, tue, wed, thu, fri, sat, sun)
hour | hour (0-23)
minute | minute (0-59)
second  | second (0-59)

The following table lists all the available expressions applicable in cron-style schedules.

Expression Types  | Fields   |   Description
-------------------|-----------|---------------------------
\* | Any | Fire on every value
\*/a | Any | Fire every a values, starting from the minimum
a-b | Any | Fire on any value within the a-b range (a must be smaller than b)
a-b/c | Any | Fire every c values within the a-b range
xth y | Any | Fire on the x -th occurrence of weekday y within the month
last x | Any | Fire on the last occurrence of weekday x within the month
Last | Any | Fire on the last day within the month
x,y,z | Any | Fire on any matching expression; can combine any number of any of the above expressions

## Example Uses

- Scheduled pull transfers from partner site.
- Scheduled outbond transfer (Part of a transfer workflow)
- Scheduled Housekeeping

## Process Flow

<IMG>
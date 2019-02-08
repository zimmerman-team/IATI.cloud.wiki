# Task queue management

It allows the user the control a set of task designed to manage a set of ETL options. A user can either add a new task without a timed interval '['cron-job'](https://en.wikipedia.org/wiki/Cron)' (directly effecting the system) or the user can add a task with a scheduled task.

## Non scheduled tasks
![](https://user-images.githubusercontent.com/961036/52486134-a691df80-2bba-11e9-8b73-160ad9ec68a7.png)

The tasks have been grouped into a different set:

**Registry synchronisation tasks**
* Perform initial tasks
* Update codelists from IATI registry
* Add new sources from IATI Registry

**Parse Tasks**
* Add new sources from IATI Registry and parse all sources
* Parse all IATI source currently in OIPA
* Parse all sources from a publisher

**Force parse tasks**
* Force parse all IATI sources currently in OIPA
* Force parse all sources from a publisher

**Dataset management tasks**
* Find and replace dataset URL's

**Geographic data tasks**
* Add/update region data
* Add/update counntry data
* Add/update adm1 data

**Currency conversion tasks**
* Update currency exchange rates
* Force update currency exchange rates

**Root traceable activities tasks**
* Update root (traceable) activities

**Dummy Test tasks**

**Docstore tasks**
* Collect Documents



## Scheduled tasks
![](https://user-images.githubusercontent.com/961036/52486214-d345f700-2bba-11e9-8716-d5e79646295e.png)

This provides the user with the following options as above but with the options to set a timed interval to the task.




# Maintenance Operations

## Mobile Lab Inspection
| Action | Done | Remarks |
| :--- | :---: | :--- |
| Check that all devices are connected to Wi-Fi |  - [ ] | |
| Browse from several devices to check if the Wi-Fi network is available | - [ ] | |

## Database Maintenance
PostgreSQL, like any database software, requires that certain tasks be performed regularly to achieve optimum performance.
The following procedures are the most common:
* The creation of backup copies of the data on a regular schedule.
* Periodic "vacuuming" of the database.
* Audit Log file management (by default, PostgreSQL is installed with Audit log activated.
To deactivate the feature: update file PostgreSQL\9.6\data\postgresql.auto.conf to setting logging_collector = 'off'

For more information, see https://www.postgresql.org/docs/9.6/static/maintenance.html.

## Logs and TMP Cleanup
Despite the fact that the logs of MC are remove older data, there are still some conditions that will cause certain log files to grow significantly. For example, the application packager log, MC audit.log, DB audit log, and so forth.

There is a need to monitor the size of those logs and perform cleanup actions from time to time.
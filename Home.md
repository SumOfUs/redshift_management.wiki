## How to Re-sync Redshift Tables

Syncing is managed by the AWS Database Migration Service. If any tables should become out of sync then follow these steps:

1) Visit the [DMS dashboard](https://us-west-2.console.aws.amazon.com/dms/home?region=us-west-2#tasks)

2) Select the checkbox for the relevant task

3) Click the stop button in the menu bar at the top of the dashboard

4) Wait for the task to successfully stop

5) Click the start/resume button the in menu bar. A modal will appear.

6) Select the restart option from the modal followed by the restart button.

7) You're done!

## How do I know which task I should restart?

This depends on the affected table. Each task handles a subset of tables:

* _tables-actionfield-mailing-useragent_ for core_actionfield, core_mailing and core_useragent
* _core_usermailing_ for core_usermailing
* _core-open_ for core_open
* _core_action_ for core_action
* _r-l_ for everything else


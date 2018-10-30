# Upgrade Process

Due to the critical business value of the system, it is important that the upgrade process be rolled out in very organized and robust way. Follow these best practices:
* Never upgrade in place: use two environments, your current system and another, a new installation, running in parallel. Follow the procedure as how to migrate an MC server: [Migrate Server](https://admhelp.microfocus.com/mobilecenter/en/latest/Content/migrate_server.htm)
* Make backups: not just before an upgrade, but regularly. MC doesn’t store transactional data in the DB, but it is still good practice to keep your data safe.
* Compatibility check: allow your end users to re-run their tests and actions with a new system to assure compatibility of their assets with the new version before going live.
* Leverage tools provided by the vendor: do not try to adopt/modify the system manually. Example: migration tool for mobile applications
* Plan the migration and execute: plan your actions before, during and after the upgrade.

The following flow can be suggested for typical upgrade process (Staging env):
* Backup the current MC Production DB and restore it on a staging env.
* Backup the current MC Production settings (LDAP config, extended integrations, etc.). MC stores all this information in the DB, but you may still want to take few screenshots
for your convenience.
* Upgrade the iOS Packaging service which will be used for Agents distribution post an
upgrade.
* Perform an MC Server upgrade. Note: Consider not to upgrade the applications during
the upgrade itself, since it adds a significant amount of time (1-2 min per each app
version). You can always run the standalone application upgrader tool afterwards.
* Verify the system data integrity (users, tenants, apps)
* Perform upgrade on the Connectors machines and verify that they are working
* Redistribute new Agents to the Connectors (Connectors page)
* Perform a devices reconnect (Connector page and verify devices availability
* Perform end2end verification of the device usage flow
* Run Mobile Apps upgrade (this can take some time, depends on amount of the apps)

Note: If no iOS packaging service is used, perform a manual re-sign of new iOS agents and distribute it to the connectors.
In case of any failure in the upgrade process, please verify the installation/upgrade log.

[Next](panama69/mobile-center-admin-best-practices/wiki/Packaging-Services)
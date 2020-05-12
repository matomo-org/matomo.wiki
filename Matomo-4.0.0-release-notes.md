Doc to keep track of important 4.0.0 release notes.

* Mention dropped support for IE 10 for the Matomo App (not tracking)
* Mention we dropped tracking support for older browsers like IE6 or IE7 that don't support `JSON` API
* Dropped support for LoginHttpAuth
* Deprecation of page generation time metric
* Limit action names (including event name, category, action, etc) in https://github.com/matomo-org/matomo/issues/14535
* PHP tracker will throw exceptions on error https://github.com/matomo-org/matomo-php-tracker/pull/65 

Todo also:
* Document the new data limit from https://github.com/matomo-org/matomo/issues/14535 in https://matomo.org/docs/data-limits/

## Downgrading to Matomo 3

SQLs to undo schema changes made in Matomo 4 in order to downgrade to Matomo 3:

```sql
ALTER TABLE matomo_user ADD COLUMN alias VARCHAR(45) NOT NULL;
ALTER TABLE matomo_user ADD COLUMN token_auth CHAR(32) NOT NULL;
UPDATE matomo_user set token_auth = MD5(CONCAT(NOW(), UUID()));

ALTER TABLE `matomo_log_link_visit_action` CHANGE `pageview_position` `interaction_position` MEDIUMINT UNSIGNED DEFAULT NULL;
```

Replace the DB talbe prefix `matomo_` as needed.
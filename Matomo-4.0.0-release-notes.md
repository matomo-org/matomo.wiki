Doc to keep track of important 4.0.0 release notes.

* Mention dropped support for IE 10 for the Matomo App (not tracking)
* Mention we dropped tracking support for older browsers like IE6 or IE7 that don't support `JSON` API
* Dropped support for LoginHttpAuth
* Deprecation of page generation time metric
* Limit action names (including event name, category, action, etc) in https://github.com/matomo-org/matomo/issues/14535
* PHP tracker will throw exceptions on error https://github.com/matomo-org/matomo-php-tracker/pull/65 
* Log importer now requires Python 3

Todo also:
* Document the new data limit from https://github.com/matomo-org/matomo/issues/14535 in https://matomo.org/docs/data-limits/

## Migrating templates to Twig 3

Matomo 4 uses Twig 3 instead of Twig 1. This update brings a lot of changes within Twig, as all deprecations from Twig 1 and Twig 2 have been removed. You can find details on that on this deprecation lists.

https://twig.symfony.com/doc/1.x/deprecated.html
https://twig.symfony.com/doc/2.x/deprecated.html

Changes from those lists we had to apply in core:

* Adding an if condition on a for tag is deprecated in Twig 2.10. Use a filter filter or an “if” condition inside the “for” body instead (if your condition depends on a variable updated inside the loop).

eg. 
```
{% for id,name in list if id > 17 %}
```
becomes
```
{% for id,name in list|filter(id=> id > 17) %}
```

* The spaceless tag is deprecated in Twig 2.7. Use the spaceless filter instead or {% apply spaceless %} (the Twig\Node\SpacelessNode and Twig\TokenParser\SpacelessTokenParser classes are also deprecated).

e.g. `{% spaceless %}` becomes `{% apply spaceless %}`

* The sameas and divisibleby tests are deprecated in favor of same as and divisible by respectively.

e.g. `divisibleby(2)` becomes `divisible by(2)`


## Downgrading to Matomo 3

SQLs to undo schema changes made in Matomo 4 in order to downgrade to Matomo 3:

```sql
ALTER TABLE matomo_user ADD COLUMN alias VARCHAR(45) NOT NULL;
ALTER TABLE matomo_user ADD COLUMN token_auth CHAR(32) NOT NULL;
UPDATE matomo_user set token_auth = MD5(CONCAT(NOW(), UUID()));

ALTER TABLE matomo_log_visit ADD COLUMN config_gears TINYINT(1) NOT NULL;
ALTER TABLE matomo_log_visit ADD COLUMN config_director TINYINT(1) NOT NULL;

ALTER TABLE `matomo_log_link_visit_action` CHANGE `pageview_position` `interaction_position` MEDIUMINT UNSIGNED DEFAULT NULL;
UPDATE matomo_option set option_value = '3.13.6' where option_value like '4.0.0%';
```

Replace the DB table prefix `matomo_` as needed.
Doc to keep track of important 4.0.0 release notes.

* 
* See beta changelog for all the details: https://matomo.org/changelog/matomo-4-0-0-b2/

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

see https://matomo.org/faq/how-to/how-do-i-downgrade-from-matomo-4-to-matomo-3/

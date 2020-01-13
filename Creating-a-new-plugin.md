When creating a new plugin, we do the following steps:

* We don't use a `master` branch but instead we create a branch like `4.x-dev` depending on what is currently the major release number.
* We set the version number in `plugin.json` to eg `4.0.0` depending on the current major version number of Matomo. We don't set it to eg `1.0.0`. If the plugin goes through a beta first, we use `0.X.X` version number until it is out of beta.
Morf provides:
1. A reliable way to migrate/upgrade a database schema in conjunction with changes to an application.
1. That upgrade functionality in a consistent way across multiple database platforms.
1. An general SQL abstraction layer that allows applications to be written independent of the database.
1. Tooling to support testing your application, in particular its interactions with the database.

In order to achieve this, Morf is opinionated about how construct your database schema: It doesn't allow the use of all database types - it only allows those that are supported across multiple platforms. It also doesn't allow the use of stored procedures - since these are not portable.

# Differences from other migration tools
[Liquibase](http://www.liquibase.org/) and [FlyWay](https://flywaydb.org/) are similar tools that are widely used.

While they both support many different database platforms, both Liquibase and FlyWay are primarily aimed at applications that deploy to a single database type. They tend to encounter difficulties if the application must be deployed on many different database platforms. Liquibase has a set of [Changes](http://www.liquibase.org/documentation/changes/index.html) which provides some degree of abstraction, but it is impossible to execute complex SQL via this model.

Morf has been built to support Alfa Systems - a large enterprise application which is deployed onto multiple database platforms. The upgrade system allows engineers to define an upgrade step once and be confident it will work on all platforms. It also allows them to write a test for that upgrade step, providing xml-format "start positions" and "end positions" that can be executed in JUnit.

# When to use Morf
* You have an application which you want to be able to run over multiple database platforms.
* You need complex upgrade steps, requiring custom SQL.
* You want to be able to test your upgrades.

# When not to use Morf
Because it is opinionated, you may find Morf limits you in some situations. In those cases you might be better off with one of the other migration tools.

Don't use Morf if you:
* Only ever deploy to one database platform (Other tools may give you more options)
* Need stored procedures (Morf does not support them)
* Have a highly-tuned schema (Morf only supports a limited set of types - though more could be added)



## Disclaimer

We are still in the progress of documenting Morf as a standalone product. It previously existing as part of Alfa Systems, and is still tied to it in some awkward ways.  We're working towards finalising what the "official" API looks like.  These instructions will help you to get going, but please don't be tempted to integrate it into a production application yet, and wait instead for the API to stabilise.

## Get Morf

We are not deploying patches to Maven Central yet.  To build the JARs, download the code and run the Maven build.  There's nothing particularly unusual, and it should just work out of the box.

You will need the following on your classpath:

* `morf-core.jar`
* The JAR for your target database platform.  If you want to just play without needing to set up a physical database, just use `morf-h2.jar` to use an in-memory database.
* The JDBC driver jar for your target database platform. (Morf does not include dependencies on JDBC drivers)

## Define your schema

Create a class with a `main` method.

First, we need to tell Morf what your __target__ database schema should look like.  This is used for several things:

* __Initial deployment__.  It is possible to integration Morf with an existing application with an existing database structure, and Morf will recreate that initial schema on startup.  You don't need to create an "init" upgrade step which creates that position.
* __Forward verification__. Verifying that the new/unprocessed upgrade steps, when applied to the current schema, will produce the target schema.  Morf checks your unprocessed upgrade steps and confirms that they will result in the target schema _before doing anything_.  This is a powerful protection against broken upgrade steps.
* __Reverse verification__. Verifying that _reverse_ applying the new/unprocessed upgrades steps to the target schema results in the _current_ schema.  This is a belt-and-braces additional check which can show up some specific types of upgrade step problem.

To define the schema, add the following:

```
import static org.alfasoftware.morf.metadata.DataType.BIG_INTEGER;
import static org.alfasoftware.morf.metadata.DataType.STRING;
import static org.alfasoftware.morf.metadata.SchemaUtils.column;
import static org.alfasoftware.morf.metadata.SchemaUtils.schema;
import static org.alfasoftware.morf.metadata.SchemaUtils.table;
import static org.alfasoftware.morf.upgrade.db.DatabaseUpgradeTableContribution.deployedViewsTable;
import static org.alfasoftware.morf.upgrade.db.DatabaseUpgradeTableContribution.upgradeAuditTable;
...
Schema targetSchema = schema(
  deployedViewsTable(),
  upgradeAuditTable(),
  table("Test1").columns(
    column("id", BIG_INTEGER).autoNumbered(1),
    column("val", STRING, 100)
  ),
  table("Test2").columns(
    column("id", BIG_INTEGER).autoNumbered(1),
    column("val", STRING, 100)
  )
);
```

This defines two tables called `Test1` and `Test2`.  It doesn't actually do anything though.

## Specify database connection

The simplest way to specify connection details is using a `ConnectionResourcesBean`.  We will use an in-memory H2 database.

```
ConnectionResourcesBean connectionResources = new ConnectionResourcesBean();
connectionResources.setDatabaseType("H2");
connectionResources.setHostName("localhost");
connectionResources.setDatabaseName("test");
connectionResources.setUserName("test");
connectionResources.setPassword("test");
```

## Deploy the initial schema

To connect to the empty in-memory DB and deploy the initial schema, add the following:

```
// No initial upgrades
Collection<Class<? extends UpgradeStep>> upgradeSteps = new HashSet<>();

Deployment.deploySchema(targetSchema, upgradeSteps, connectionResources);
```

Note that those `upgradeSteps` are not actually run.  In an initial database deployment, they are simply automatically marked as completed and the database is initialised directly to the target position.

Add the following afterwards to open the H2 inspector so you can see the database schema:

```
new H2DatabaseInspector(connectionResources).inspect();
```

You should see that your schema has been deployed.

## Add an upgrade

We're now going to take our start position and upgrade it.  Remember, we're working with an in-memory DB, so _append_ the following to your existing code so it starts with the deployed schema from the previous exercise.

Firstly, we must define a new schema which represents our new target.  We do this by extending the previous one:

```
// Define a composite schema
targetSchema = schema(
    targetSchema, // Combining this
    schema(       // And this
      table("Test3").columns(
        column("id", BIG_INTEGER).autoNumbered(1),
        column("val", STRING, 100)
      )
    ),
    schema(       // And this
      view("Test3View", select().from("Test3"))
    )
  );
```

Note that we have defined both a new table and a new view.  Views are created automatically as required - no upgrade steps are needed.  However, we now need to define an upgrade to create the `Test3` table.

Add the following inner class to define the upgrade:

```
import static org.alfasoftware.morf.sql.SqlUtils.field;
import static org.alfasoftware.morf.sql.SqlUtils.insert;
import static org.alfasoftware.morf.sql.SqlUtils.select;
import static org.alfasoftware.morf.sql.SqlUtils.tableRef;
...
  @Sequence(1496853841)
  @UUID("d962f6d0-6bfe-4c9f-847b-6319ad99ba54")
  @Version("0.0.1")
  public static final class CreateTest3 implements UpgradeStep {

    @Override
    public String getJiraId() {
      return "FOO-1";
    }

    @Override
    public String getDescription() {
      return "Create table Test3";
    }

    @Override
    public void execute(SchemaEditor schema, DataEditor data) {
      schema.addTable(
        table("Test3").columns(
          column("id", BIG_INTEGER).autoNumbered(1),
          column("val", STRING, 100)
        )
      );
      data.executeStatement(
        insert()
        .into(tableRef("Test3"))
        .from(
          select(
            field("id"),
            field("val"))
          .from("Test1")
        )
      );
    }
  }
```

Add your upgrade to the "master" set of upgrades:

```
upgradeSteps.add(CreateTest3.class);
```

And finally run the upgrade and view your handiwork:

```
new SqlScriptExecutorProvider(connectionResources).get()
  .execute(Upgrade.createPath(targetSchema, upgradeSteps, connectionResources).getSql());
new H2DatabaseInspector(connectionResources).inspect();
```

## Define initial upgrades

When deploying a mature application with an existing chain of upgrade steps, you want to call `Deployment` with the existing set, so these can be marked processed on startup.  The final code below shows this in action.

## The final code

```
import static org.alfasoftware.morf.metadata.DataType.BIG_INTEGER;
import static org.alfasoftware.morf.metadata.DataType.STRING;
import static org.alfasoftware.morf.metadata.SchemaUtils.column;
import static org.alfasoftware.morf.metadata.SchemaUtils.schema;
import static org.alfasoftware.morf.metadata.SchemaUtils.table;
import static org.alfasoftware.morf.metadata.SchemaUtils.view;
import static org.alfasoftware.morf.sql.SqlUtils.field;
import static org.alfasoftware.morf.sql.SqlUtils.insert;
import static org.alfasoftware.morf.sql.SqlUtils.select;
import static org.alfasoftware.morf.sql.SqlUtils.tableRef;
import static org.alfasoftware.morf.upgrade.db.DatabaseUpgradeTableContribution.deployedViewsTable;
import static org.alfasoftware.morf.upgrade.db.DatabaseUpgradeTableContribution.upgradeAuditTable;

import java.sql.SQLException;
import java.util.Collection;
import java.util.HashSet;

import org.alfasoftware.morf.diagnostics.H2DatabaseInspector;
import org.alfasoftware.morf.jdbc.ConnectionResourcesBean;
import org.alfasoftware.morf.metadata.Schema;
import org.alfasoftware.morf.upgrade.DataEditor;
import org.alfasoftware.morf.upgrade.Deployment;
import org.alfasoftware.morf.upgrade.SchemaEditor;
import org.alfasoftware.morf.upgrade.Sequence;
import org.alfasoftware.morf.upgrade.UUID;
import org.alfasoftware.morf.upgrade.Upgrade;
import org.alfasoftware.morf.upgrade.UpgradeStep;
import org.alfasoftware.morf.upgrade.Version;

public class MorfDeploy {

  public static void main(String[] args) throws SQLException {

    // Define the target database schema
    Schema targetSchema = schema(
      deployedViewsTable(),
      upgradeAuditTable(),
      table("Test1").columns(
        column("id", BIG_INTEGER).autoNumbered(1),
        column("val", STRING, 100)
      ),
      table("Test2").columns(
        column("id", BIG_INTEGER).autoNumbered(1),
        column("val", STRING, 100)
      )
    );

    // Any upgrade steps which lead to the baseline.  These will be
    // assumed to have already run.
    Collection<Class<? extends UpgradeStep>> upgradeSteps = new HashSet<>();
    upgradeSteps.add(CreateTest1.class);
    upgradeSteps.add(CreateTest2.class);

    // And the database
    ConnectionResourcesBean connectionResources = new ConnectionResourcesBean();
    connectionResources.setDatabaseType("H2");
    connectionResources.setHostName("localhost");
    connectionResources.setDatabaseName("test");
    connectionResources.setUserName("test");
    connectionResources.setPassword("test");

    // Deploy the schema
    Deployment.deploySchema(targetSchema, upgradeSteps, connectionResources);

    // Open the H2 database inspector so you can play with the database
    new H2DatabaseInspector(connectionResources).inspect();

    // Now let's extend the schema, with an extra table and a view
    targetSchema = schema(
      targetSchema,
      schema(
        table("Test3").columns(
          column("id", BIG_INTEGER).autoNumbered(1),
          column("val", STRING, 100)
        )
      ),
      schema(
        view("Test3View", select().from("Test3"))
      )
    );

    // Add the upgrade to create it
    upgradeSteps.add(CreateTest3.class);

    // Run the upgrade
    new SqlScriptExecutorProvider(connectionResources).get().execute(Upgrade.createPath(targetSchema, upgradeSteps, connectionResources).getSql());

    // Open the H2 database inspector so you can play with the database
    new H2DatabaseInspector(connectionResources).inspect();
  }


  @Sequence(1496853575)
  @UUID("e3667c15-74b5-4bed-b87f-36a5f686e8db")
  @Version("0.0.1")
  public static final class CreateTest1 implements UpgradeStep {

    @Override
    public String getJiraId() {
      return "FOO-1";
    }

    @Override
    public String getDescription() {
      return "Create table Test1";
    }

    @Override
    public void execute(SchemaEditor schema, DataEditor data) {
      schema.addTable(
        table("Test1").columns(
          column("id", BIG_INTEGER).autoNumbered(1),
          column("val", STRING, 100)
        )
      );
    }
  }


  @Sequence(1496853658)
  @UUID("94a97d5a-2ac6-46fd-9249-dc61b1b8c90a")
  @Version("0.0.1")
  public static final class CreateTest2 implements UpgradeStep {

    @Override
    public String getJiraId() {
      return "FOO-1";
    }

    @Override
    public String getDescription() {
      return "Create table Test2";
    }

    @Override
    public void execute(SchemaEditor schema, DataEditor data) {
      schema.addTable(
        table("Test2").columns(
          column("id", BIG_INTEGER).autoNumbered(1),
          column("val", STRING, 100)
        )
      );
    }
  }


  @Sequence(1496853841)
  @UUID("d962f6d0-6bfe-4c9f-847b-6319ad99ba54")
  @Version("0.0.1")
  public static final class CreateTest3 implements UpgradeStep {

    @Override
    public String getJiraId() {
      return "FOO-1";
    }

    @Override
    public String getDescription() {
      return "Create table Test3";
    }

    @Override
    public void execute(SchemaEditor schema, DataEditor data) {
      schema.addTable(
        table("Test3").columns(
          column("id", BIG_INTEGER).autoNumbered(1),
          column("val", STRING, 100)
        )
      );
      data.executeStatement(
        insert()
        .into(tableRef("Test3"))
        .from(
          select(
            field("id"),
            field("val"))
          .from("Test1")
        )
      );
    }
  }
}
```
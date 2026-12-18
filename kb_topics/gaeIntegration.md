# Google App Engine (GAE)

[← Back to API Index](../reference.md)

---

## KB Topic: Google App Engine (GAE)

### Description
Google App Engine is Google's managed servlet environment. A SmartClient or Smart GWT application using the SmartClient Server Framework deploys to App Engine standard as an ordinary web application: an exploded war with an `appengine-web.xml`, sent up with `gcloud app deploy`.

**Runtime.** The server framework is a `javax.servlet` application. The `java17` runtime serves `javax.servlet` by default. The `java21` runtime serves Jakarta EE 10 by default and cannot run it unless the Jakarta EE 8 stack is selected in `appengine-web.xml`:

```
 <system-properties>
   <property name="appengine.use.EE8" value="true"/>
 </system-properties>
 
```
Both runtimes run a newer JVM than the Java 8 configuration this release is tested on.

**Data.** Cloud SQL for MySQL works with [SQL DataSources](sqlDataSource.md#kb-topic-sql-datasources) and with [JPA](jpaIntegration.md#kb-topic-integration-with-jpa) unchanged: the connection goes through Google's Cloud SQL Java Connector, which is a JDBC socket factory named in the URL, so nothing else in the configuration differs from any other MySQL database:

```
 sql.GoogleCloudSQL.database.type: mysql
 sql.GoogleCloudSQL.interface.type: driverManager
 sql.GoogleCloudSQL.driver: com.mysql.cj.jdbc.Driver
 sql.GoogleCloudSQL.driver.url: jdbc:mysql:///DB_NAME?cloudSqlInstance=PROJECT:REGION:INSTANCE&socketFactory=com.google.cloud.sql.mysql.SocketFactory
 sql.GoogleCloudSQL.interface.credentialsInURL: false
 sql.GoogleCloudSQL.driver.user: DB_USER
 sql.GoogleCloudSQL.driver.password: DB_PASSWORD
 
```
The connector authenticates as the App Engine service account, which needs the Cloud SQL Client role. App Engine's own Datastore has no built-in connector; see [writeCustomDataSource](writeCustomDataSource.md#kb-topic-custom-server-datasources) for the approach.

**Jars.** The application supplies the connector, `com.google.cloud.sql:mysql-socket-factory-connector-j-8`, and MySQL Connector/J, as it supplies every JDBC driver. The connector's dependency tree includes libraries that `lib/` already carries at other versions, Guava and SLF4J among them, and two versions of one library on a classpath produce failures that are hard to trace. Deploy one copy of each: either a connector build that shades and relocates its dependencies, or one checked against the versions in `lib/`.

This release includes no App Engine samples or Maven archetypes.

### See Also

- [jpaIntegration](jpaIntegration.md#kb-topic-integration-with-jpa)

---

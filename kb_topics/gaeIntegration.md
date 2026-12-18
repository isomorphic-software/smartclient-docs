# Google App Engine (GAE)

[← Back to API Index](../reference.md)

---

## KB Topic: Google App Engine (GAE)

### Description
Google App Engine is Google's managed servlet environment. A SmartClient or Smart GWT application using the SmartClient Server Framework deploys to App Engine standard as an ordinary web application: an exploded war with an `appengine-web.xml`, sent up with `gcloud app deploy`.

**Runtime.** The server framework is a Jakarta Servlet 5 application, so it needs the `java21` runtime, which serves Jakarta EE 10 by default; declare it as ``<runtime>`java21`</runtime>`` in `appengine-web.xml`. The `java17` runtime serves `javax.servlet` only and cannot run it. The `java21` runtime is Jetty 12 on JDK 21, outside the Java 17 / Jetty 11 configuration the framework is tested on; the samples below were verified on App Engine's development server for that runtime, and nothing is known to fail there.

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

**Jars.** The connector ships with Smart GWT EE as the `cloudsql-connector-shaded` jar in `lib/`: Google's Cloud SQL Java Connector and the parts of its dependency tree that `lib/` does not already carry, repackaged into one jar. Deploy it alongside the other framework jars. Maven builds depend on Google's artifact directly, `com.google.cloud.sql:mysql-socket-factory-connector-j-8`. MySQL Connector/J is supplied by the application, as every JDBC driver is.

**Samples.** The Smart GWT EE distribution includes two deployable samples under `samples/`: `gae-cloudSQL` (SQL DataSources) and `gae-JPA-cloudSQL` (Hibernate JPA entities), each with a README covering the Cloud SQL setup, the local development server and deployment. The same two shapes are available as Maven archetypes, `archetype-smartgwt-example-gae` and `archetype-smartgwt-example-gaejpa`; see [mavenSupport](mavenSupport.md#kb-topic-maven-support).

### See Also

- [jpaIntegration](jpaIntegration.md#kb-topic-integration-with-jpa)

---

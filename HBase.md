## Configuration

`hbase-site.xml` in classpath

## Connection

```java
Configuration hc = HBaseConfiguration.create();
UserGroupInformation.setConfiguration(hc);
UserGroupInformation.loginUserFromKeytab(principal, keytabPath);
# Threadsafe
conn = ConnectionFactory.createConnection(hc);
...
conn.close()
```

## Table

```java
Connection conn;
TableName tableName;
# Not threadsafe
Table table = conn.getTable(tableName);
...
table.close();
```

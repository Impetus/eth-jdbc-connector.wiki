Integration of spark with ethereum  has been done in two ways-

### 1. Using Spark JDBC component
[Spark](https://spark.apache.org/) provides a way to connect to other data sources via [JDBC](https://spark.apache.org/docs/2.0.0/sql-programming-guide.html#jdbc-to-other-databases). We can use this feature to connect to ethereum network through ethereum jdbc driver.

Refer below link for detailed information-

[Ethereum JDBC with Spark](https://github.com/Impetus/eth-jdbc-connector/wiki/Ethereum-JDBC-with-Spark)

### 2. Ethereum spark connector
We have build a connector which will use [Spark](https://spark.apache.org/) for query processing in a distributed manner. 

Refer below link for detailed informantion

[Ethereum Spark Connector](https://github.com/Impetus/eth-jdbc-connector/wiki/Ethereum-Spark-Connector)